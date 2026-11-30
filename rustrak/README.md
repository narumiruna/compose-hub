# Rustrak

Self-hosted error tracking for Sentry SDKs. This stack uses SQLite and stores its data in `./data/`.

## Quick start

From this directory, copy the environment template and give the container user write access to `data/`:

```sh
cp .env.example .env
mkdir -p data
sudo chown 65532:65532 data
```

Generate `SESSION_SECRET_KEY` with `openssl rand -hex 32`. In `.env`, set that key and set `CREATE_SUPERUSER` to your administrator's `email:password`.

Run `just up` and sign in at <http://localhost:8086>. After you sign in, remove `CREATE_SUPERUSER` from `.env` and run `just up` again to remove the bootstrap credentials from the container. Keep the same session key.

If you expose Rustrak to the internet, use an HTTPS reverse proxy and set `PUBLIC_URL` in `.env` to your public HTTPS address. Rustrak uses this address in Sentry DSNs and alert links. Run `just up` to apply changes.

## Pocket ID SSO (optional)

Create a Pocket ID OIDC client and grant access to the intended user groups. Set its callback URL to `https://<your-rustrak-host>/auth/sso/callback`. Set the issuer URL, client ID, client secret, and redirect URL in `.env`. `OIDC_REDIRECT_URL` must match the client's callback URL exactly.

Set `OIDC_AUTO_PROVISION=true` only if you want eligible Pocket ID users to get Rustrak accounts on their first sign-in. Run `just up`, then open Rustrak at the HTTPS address in the callback URL and select **Continue with Pocket ID**.

Rustrak requires verified email addresses by default. Set `OIDC_REQUIRE_EMAIL_VERIFIED=false` in `.env` only if you trust the users allowed to sign in through this Pocket ID client. Run `just up` to apply the change.
