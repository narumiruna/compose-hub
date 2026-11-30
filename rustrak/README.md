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

Use an HTTPS reverse proxy if you expose Rustrak to the internet.
