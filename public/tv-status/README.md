# Standalone TV Status Build Folder

This is the source folder for the standalone TV display. Vite copies it
unchanged into:

```text
dist/tv-status/
```

That keeps the complete TV display together in one build artifact, matching
the `public/pwa/` to `dist/pwa/` workflow.

## Build

From the project root:

```text
npm run build
```

## Hostinger deployment

Run `npm run deploy:hostinger` from the project root. The package puts
`tv-status/` beside the main application's `php/` folder.

## Database Config

TV Status uses the main app's existing `public_html/set/.env` on Hostinger and
the repository-root `.env` locally. It reads the shared `DB_*` settings by
default. Any `TV_DB_*`, `TV_TIMEZONE`, or `TV_REFRESH_SECONDS` settings belong
in that same file.

## Subdomain Setup

Point the subdomain document root to this folder:

```text
public_html/set/tv-status
```

Then open:

```text
https://status.your-domain.com/
```

The header location selector loads only the queue, bookings, and billing data
for the chosen active branch. The selection is retained in the page URL, for
example:

```text
https://status.your-domain.com/?branch=MAIN
```

## Validation

- Open `/status.php` and confirm it returns JSON with `"success":true`.
- Confirm the response includes `branch` and `branches`.
- Open `/` and confirm changing the location refreshes the queue, booking, and payment sections.
