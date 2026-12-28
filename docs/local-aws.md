# Local AWS with Floci

Password-reset email goes through the Amazon SES API and cloud export through
the S3 API, and both are developed and tested against those APIs emulated
locally by [Floci](https://floci.io) on one endpoint, `http://localhost:4566`.
The code uses the official AWS SDK v3 clients; it is free, works offline and
needs no AWS account. **Beta is not deployed on AWS and there is no AWS
account.** Targeting real AWS is a documented plan
([below](#moving-to-real-aws-the-plan)): the same code with different
environment variables — no branch says "if local".

Compose wires it up: `floci` is the emulator, `aws-init` is a one-shot AWS CLI
container that runs `scripts/floci-init.sh` (idempotent) to create the
`beta-exports` bucket, block public access, expire `exports/` after a day and
verify the `EMAIL_FROM` sender in SES, and `api`/`worker` wait for it to finish.
Floci relays every email SES sends to `mailpit` over SMTP, so a reset email
lands in a real inbox UI. Floci's state is disposable: restarting it starts
from empty, and `aws-init` recreates the bucket.

| Variable                                      | Default                             | Purpose                                                                                    |
| --------------------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------ |
| `EMAIL_PROVIDER`                              | `none` (`ses` under Compose)        | `resend` \| `ses` \| `none`. Unset with `RESEND_API_KEY` set means `resend`, as before.    |
| `EMAIL_FROM`                                  | unset (`Beta <no-reply@beta.test>`) | Sender; required by `resend` and `ses`, and startup fails with a clear message without it. |
| `AWS_REGION`                                  | `us-east-1`                         |                                                                                            |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | unset (`test`/`test` locally)       | Unset would mean the SDK's default credential chain (an IAM role). Never logged.           |
| `AWS_ENDPOINT_URL`                            | unset (`http://floci:4566`)         | Where the API and worker reach AWS. Unset would mean real AWS.                             |
| `AWS_PUBLIC_ENDPOINT_URL`                     | unset (`http://localhost:4566`)     | Only for signing URLs the browser opens — the browser cannot resolve `floci`.              |
| `S3_EXPORT_BUCKET`                            | unset (`beta-exports`)              | Unset turns cloud export off; `POST /api/export/cloud` then answers 404.                   |
| `EXPORT_URL_TTL_SECONDS`                      | `900`                               | Lifetime of the presigned download URL.                                                    |

Values in parentheses are what Compose sets. If you used Resend through `.env`
before, add `EMAIL_PROVIDER=resend` there: Compose now defaults to `ses`.

**Why two endpoints.** The API container reaches Floci as `http://floci:4566`;
the browser can only reach `http://localhost:4566`. A SigV4 presigned URL signs
the host, so rewriting `floci` to `localhost` afterwards would break the
signature. `S3ObjectStore` uploads with one client and presigns with a second
one configured with `AWS_PUBLIC_ENDPOINT_URL`. Presigning is local crypto, not a
network call. On real AWS both would be unset and both clients would use the
regional endpoint.

## Demo

After `pnpm dev`, give it something to show: request a reset on the "Forgot
password" screen, then sign in and press **Save export to cloud** in Settings →
Data. Then, from a host shell (the host has no AWS profile, so export Floci's
dummy credentials first):

```bash
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1

aws --endpoint-url http://localhost:4566 s3 ls s3://beta-exports --recursive   # the uploaded export
aws --endpoint-url http://localhost:4566 ses list-identities                   # the verified sender
curl -s http://localhost:4566/_aws/ses | jq                                     # every email SES sent
open http://localhost:8025                                                      # Mailpit inbox
```

`open` is macOS; use `start` on Windows and `xdg-open` on Linux.
`curl -X DELETE http://localhost:4566/_aws/ses` clears the captured emails.

The same emulator runs in CI: `test/floci.integration.test.ts` uploads through
`S3ObjectStore`, fetches the presigned URL and checks the JSON round-trips, and
sends through `SesMailer` and finds the message at `/_aws/ses`. It only runs
with `FLOCI_TESTS=1`; locally, `FLOCI_TESTS=1 pnpm --filter @beta/api test`
with `pnpm dev` up.

## Moving to real AWS: the plan

Not done — Beta runs only against Floci. This is what would change, with no
code changes, if it moved to an AWS account:

| Variable                                      | Local (Compose)             | Real AWS                                                   |
| --------------------------------------------- | --------------------------- | ---------------------------------------------------------- |
| `AWS_ENDPOINT_URL`                            | `http://floci:4566`         | unset                                                      |
| `AWS_PUBLIC_ENDPOINT_URL`                     | `http://localhost:4566`     | unset                                                      |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | `test` / `test`             | unset — the default credential chain picks up the IAM role |
| `AWS_REGION`                                  | `us-east-1`                 | your region                                                |
| `S3_EXPORT_BUCKET`                            | `beta-exports`              | your bucket                                                |
| `EMAIL_PROVIDER`                              | `ses`                       | `ses`                                                      |
| `EMAIL_FROM`                                  | `Beta <no-reply@beta.test>` | an identity verified in SES                                |

The IAM role would need no more than this:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject"],
      "Resource": "arn:aws:s3:::<bucket>/exports/*"
    },
    {
      "Effect": "Allow",
      "Action": "ses:SendEmail",
      "Resource": "*"
    }
  ]
}
```

`s3:GetObject` is there because a presigned URL carries the signer's
permissions. Two things the init script does locally would be a one-off job for
IaC or the console in a real account: the bucket's public access block and its
one-day lifecycle rule on `exports/`. And real SES starts in sandbox mode, where
it only delivers to verified recipients until production access is granted.
