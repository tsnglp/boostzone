# Deployment

BoostZone is deployed to a **DigitalOcean droplet** (`209.38.89.31`) with **Kamal 2**.
The site is served at `https://boostzone.com.au`. Kamal's proxy issues the SSL certificate (Let's Encrypt).

| Piece | Where |
| --- | --- |
| Kamal config | `config/deploy.yml` |
| Secret mapping | `.kamal/secrets` (reads env vars, holds no real secrets) |
| CI deploy workflow | `.github/workflows/deploy.yml` |
| Container registry | `ghcr.io/tsnglp/boostzone` |
| Database | `postgres:16` Kamal accessory (`boostzone-db`) on the same droplet, bound to `127.0.0.1:5432` |

## Normal deploy (automatic, recommended)

Every push to **`master`** runs the **Deploy** GitHub Actions workflow, which runs `bin/kamal deploy`.
Day-to-day work happens on `develop`:

```bash
git checkout master
git merge develop
git push origin master     # triggers the Deploy workflow
git checkout develop
```

You can also start a deploy without pushing, from GitHub or the CLI:

```bash
gh workflow run deploy.yml --ref master
```

Watch progress:

```bash
gh run list --workflow deploy.yml -L 5
gh run watch                       # follow the latest run
gh run view <run-id> --log-failed  # see why a run failed (logs expire after a while)
```

### GitHub Actions secrets used by the workflow

Set these under *Settings → Secrets and variables → Actions* (or `gh secret set NAME`):

| Secret | Purpose |
| --- | --- |
| `RAILS_MASTER_KEY` | Contents of `config/master.key` |
| `BOOSTZONE_DATABASE_PASSWORD` | Postgres password (also used as `POSTGRES_PASSWORD`) |
| `KAMAL_SSH_PRIVATE_KEY` | Private SSH key that can log in to the droplet as `root` |
| `KAMAL_SSH_KNOWN_HOSTS` | Independently verified droplet host public keys in OpenSSH `known_hosts` format |
| `POSTMARK_API_TOKEN` | Postmark token used to send contact-form email |
| `TURNSTILE_SECRET_KEY` | Cloudflare Turnstile secret key |

The registry login uses the built-in `GITHUB_TOKEN` (`packages: write`), so you don't need a registry secret.

Set `KAMAL_SSH_KNOWN_HOSTS` before deploying. Obtain the host public keys from the
DigitalOcean droplet console, rather than trusting an unauthenticated network scan:

```bash
for key in /etc/ssh/ssh_host_{rsa,ecdsa,ed25519}_key.pub; do
  [ -f "$key" ] && awk '{print "209.38.89.31 " $1 " " $2}' "$key"
done
```

Save the output as the secret, including all available keys so Kamal can verify
the algorithm it negotiates. Update the secret through the same trusted console
when the droplet or its host keys change. A host-key mismatch should be
investigated, not bypassed.

> When you add a new secret env var to the app: add it to `env.secret` in `config/deploy.yml`,
> map it in `.kamal/secrets`, add it to the `env:` block of `.github/workflows/deploy.yml`,
> and create the GitHub secret.

## Manual deploy from your machine (fallback)

Requirements: Docker is running, you have SSH access to `root@209.38.89.31`, and `config/master.key` is present.

```bash
export KAMAL_REGISTRY_USERNAME=tsnglp                 # GitHub username, not email
export KAMAL_REGISTRY_PASSWORD=<github-classic-PAT>   # scope: write:packages
export BOOSTZONE_DATABASE_PASSWORD=<same password as the running DB>
export POSTMARK_API_TOKEN=<token>
export TURNSTILE_SECRET_KEY=<secret>

bin/kamal deploy
```

Images are built for `amd64`. On Apple Silicon or ARM, Docker builds them through buildx emulation, which is slower.

`BOOSTZONE_DATABASE_PASSWORD` **must match** the password the Postgres volume was first initialised with.
Changing it later does **not** change the existing database password.

## First-time server setup (only for a new droplet)

```bash
bin/kamal setup     # installs Docker, boots the DB accessory, proxy and app
bin/kamal prepare   # alias: bin/rails db:prepare inside the app container
```

Point the `boostzone.com.au` DNS A record at the droplet IP before running `setup`. Otherwise the SSL certificate can't be issued.
If the droplet IP changes, update it in `config/deploy.yml` (`servers` and `accessories.db.host`)
and in `.github/workflows/deploy.yml` (the "Trust the droplet host key" step), then
refresh `KAMAL_SSH_KNOWN_HOSTS` using the new droplet's console.

## Useful commands (run locally)

```bash
bin/kamal logs                  # tail app logs (alias)
bin/kamal console               # Rails console (alias)
bin/kamal shell                 # bash in the app container (alias)
bin/kamal dbc                   # Rails dbconsole (alias)
bin/kamal app details           # running containers
bin/kamal app containers        # list previous versions
bin/kamal rollback <version>    # roll back to a previous image
bin/kamal accessory logs db     # Postgres logs
bin/kamal accessory reboot db   # restart Postgres
bin/kamal lock release          # clear a stale deploy lock after an interrupted deploy
```

If Kamal complains about missing secrets, export the env vars listed under *Manual deploy* first.
