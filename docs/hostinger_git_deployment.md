# Hostinger Git Branch Deployment

This project can publish a deployment-only branch containing the built React frontend at the branch root and the PHP API under `php/`.

## One-command deployment

From the repository root, run:

```powershell
npm run deploy:hostinger
```

The command:

1. runs `npm run build`;
2. fetches the latest `origin/hostinger-deploy` branch;
3. prepares a separate temporary Git worktree, leaving the current branch and uncommitted work untouched;
4. copies the contents of `dist/` to the deployment root;
5. copies `php/` to the deployment root as `php/`;
6. copies `composer.json` and `composer.lock` to the deployment root so Hostinger can install the PHP Google client into `vendor/`;
7. copies the production-safe `scripts/run-mail-worker.sh` wrapper to the deployment root as `scripts/run-mail-worker.sh`;
8. excludes runtime uploads because they live in a persistent sibling directory outside the Git deployment target;
9. uses the repository root `.htaccess` for the React fallback and same-domain PHP/API routes;
10. excludes `.env` so production secrets remain server-only;
11. commits and pushes the remaining deployment files to `origin/hostinger-deploy`.

The mail worker wrapper receives special deployment handling: it is the only file allowed from the repository `scripts/` directory, its deployed contents are normalized to Unix LF, and its Git mode is forced to executable (`100755`). Deployment stops before commit if the script is missing, contains CRLF, loses executable mode, or another development script is accidentally included.

If the remote branch does not exist, the command creates it on the first push. In this repository it already exists, so the command updates it.

Preview the deployment without fetching, committing, or pushing:

```powershell
npm run deploy:hostinger:preview
```

Reuse an existing `dist/` without rebuilding:

```powershell
npm run deploy:hostinger -- --skip-build
```

Use a different remote or branch:

```powershell
npm run deploy:hostinger -- --remote origin --branch hostinger-deploy
```

## Server-managed files

### Persistent runtime media

The Hostinger Git deployment target must be a child directory such as `public_html/set`. Runtime uploads live in the sibling directory `public_html/ipawcus_runtime_media`, which remains inside `public_html` but outside the directory replaced by Git deployment.

Required Hostinger layout:

```text
public_html/
├── set/                       # Git deployment target
└── ipawcus_runtime_media/     # persistent owner uploads
    ├── boarding_documents/
    ├── concerns/
    ├── diagnosis/
    ├── inventory_items/
    ├── inventory_receipts/
    ├── invoices/
    ├── payment_qr/
    ├── payments/
    ├── pet_profile_images/
    ├── signatures/
    └── uploads/
```

The PHP API detects this layout automatically. A custom absolute location can be provided with `IPAWCUS_RUNTIME_MEDIA_ROOT` when necessary.

### One-time backup restoration

Perform these steps in this order before the first deployment using persistent media storage:

1. In Hostinger File Manager, create `public_html/ipawcus_runtime_media`.
2. Upload the contents of these backup folders into their matching directories under `ipawcus_runtime_media`: `boarding_documents`, `concerns`, `diagnosis`, `inventory_items`, `inventory_receipts`, `invoices`, `payment_qr`, `payments`, `pet_profile_images`, `signatures`, and `uploads`.
3. Do not upload a nested `public` folder. The correct path is `public_html/ipawcus_runtime_media/payments/example.jpg`, not `public_html/ipawcus_runtime_media/public/payments/example.jpg`.
4. Set directory permissions to `755` and file permissions to `644`.
5. Add `public_html/ipawcus_runtime_media/.htaccess` with direct web access disabled, or perform one authenticated upload after deployment so the application creates this protection file automatically.
6. Confirm the Hostinger Git deployment target is `public_html/set`.
7. Copy `docs/hostinger-public-html-router.htaccess` to `public_html/.htaccess`. This keeps the public URL at `https://ipawcus.com`, routes `/api` and `/php` into `set/php`, and serves the application from `public_html/set`.
8. Deploy the corrected application and verify an existing pet image, payment proof, consent PDF, and a new test upload.

Suggested `.htaccess` content:

```apache
Options -Indexes
<IfModule mod_authz_core.c>
Require all denied
</IfModule>
<IfModule !mod_authz_core.c>
Deny from all
</IfModule>
```

The build also contains copies of local runtime media folders. The updater removes these build-time copies by default:

- `uploads/`
- `pet_profile_images/`
- `signatures/`
- `payments/`
- `payment_qr/`
- `concerns/`
- `diagnosis/`
- `boarding_documents/`
- `inventory_items/`
- `inventory_receipts/`
- `invoices/`

This prevents stale local files from replacing live customer uploads. Restore the matching runtime folders from the backup into `public_html/ipawcus_runtime_media` before deploying this version. Do not upload a nested `public` directory there.

The deployment script no longer supports including runtime media in Git. Keep regular off-server backups of `ipawcus_runtime_media`.

### `.env`

October 13 terminal verification: the production build succeeded, and `npm.cmd run deploy:hostinger:preview -- --skip-build` completed with exit code 0 after temporary-worktree permission was allowed. It staged the package, verified exclusions and executable worker configuration, and cleaned up. No fetch, commit, push or live Hostinger deployment occurred. PowerShell may display stderr npm notices as `NativeCommandError` when redirecting logs; direct execution confirmed success. Use `npm.cmd` if execution policy blocks `npm.ps1`.

Keep the production `.env` at `public_html/set/.env` on Hostinger. The PHP API and `public_html/set/tv-status/status.php` share this file. The updater excludes `.env` from the deployment commit and discards any old TV-local `.env` or `config.php` from the build package. Edit the shared file only when a production configuration value changes.

### `.htaccess`

The updater intentionally includes the repository root `.htaccess`, so React routing and same-domain API rewrite changes reach Hostinger automatically. No manual File Manager update is needed for this file after a normal deployment.

The deployed `.htaccess` blocks HTTP access to `composer.json`, `composer.lock`, and `vendor/`. Composer still reads these files from disk during deployment.

October 13 update: it also blocks `.env` variants, legacy `env`, `tmp/`, `scripts/`, `phpTestfiles/` and PHP handlers other than `php/index.php`. API clients must use the controller. Install Composer dependencies and apply the Google identity migration before enabling sign-in; see [Google setup](google_integration_testing.md). The local database readiness failure in [the audit](20261013_project_audit.md) does not establish production database status. Verify Apache restrictions on staging; the local router test does not exercise Apache.

## Connect the branch in Hostinger

In hPanel:

1. Open **Websites**, select the site, and open its dashboard.
2. Go to **Advanced > Git**.
3. Connect the GitHub account and select `JiveraDev/iPacusSystem`.
4. Select the `hostinger-deploy` branch.
5. Set the Git deployment root directory to `public_html/set`, not to all of `public_html`.
6. Deploy, then enable automatic deployment if desired.

The deployment branch already has `index.html`, frontend assets, `.htaccess`, and `php/` at its root. Hostinger may continue serving the fixed `public_html` document root; the permanent `public_html/.htaccess` router forwards requests internally to `set` while keeping `ipawcus_runtime_media` outside the Git deployment target.

## Mail queue cron job

Create a Hostinger Custom cron job that runs every minute (`* * * * *`). Use the sub-minute wrapper so scheduled messages are checked five times during that minute instead of only once:

```bash
/bin/sh /home/YOUR_HOSTINGER_USER/domains/ipawcus.com/public_html/set/scripts/run-mail-worker.sh
```

Replace `YOUR_HOSTINGER_USER` with the hosting account's home directory name. The wrapper uses `flock` when available so overlapping cron launches do not create competing loops. It checks every 10 seconds by default and calls the PHP worker quietly. If Custom cron cannot run shell scripts, use the PHP worker directly once per minute as a fallback:

```bash
php /home/YOUR_HOSTINGER_USER/domains/ipawcus.com/public_html/set/php/mail_queue_worker.php --limit=25
```

Running the PHP command manually prints queue timing diagnostics. `oldest` is the age of the oldest still-pending message; `max wait` is how long the oldest message claimed by that run waited before processing. If both stay low but the message reaches the inbox late, the delay is after SMTP acceptance and must be investigated with the SMTP provider or recipient mail provider.

This same worker generates scheduled booking/TODO reminders before it processes the queue. Task-start and task-end mail has the highest queue priority, while advance reminders are also prioritized above routine email. Dedupe keys prevent the same task phase from being emailed twice.

## Staff activity files

Run `DDL/20260920_01_user_activity_log_file.sql` once before deploying staff activity history. This adds a file reference to `users` without creating a log table. The application writes protected per-user files under `public_html/ipawcus_runtime_media/staff_activity/`, outside the Git deployment target. See `docs/staff_activity_history.md` for the recorded events and backup details.

## Important checks

- Keep the real production `.env` on Hostinger; the script never copies the local `.env` files.
- Confirm `VITE_API_BASE_URL` is correct before building. The current same-domain layout expects `https://ipawcus.com/php/index.php` or the `/api` rewrite.
- Back up live uploads and the database before switching the website's connected Git branch.
- Database migrations are not run by this command.
- After deployment, check the landing page, login, a PHP API request, PWA files, uploads, and browser refresh on a nested React route.
