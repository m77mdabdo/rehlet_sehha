# Security & quality audit — November 2026

Scope: PHP dependencies, front-end dependencies, application code (Laravel 12), configuration, tests and static analysis.

## Result

| Check | Before | After |
|---|---|---|
| Known-vulnerable PHP packages (production) | 7 packages, 18 advisories | 0 |
| Known-vulnerable PHP packages (dev) | symfony/yaml, 1 advisory | 0 |
| npm advisories (build tooling) | 4 (2 critical, 2 high) | 0 |
| Test suite | 937 / 938 pass | 937 / 938 pass |
| PHPStan (project config) | no errors | no errors |

The one failing test (`AdminPanelBookingTest › busts the caches when settings are written`) validates an email address with a DNS lookup, so it fails only on a machine without DNS. It passes in a normal environment.

## Fixed

### Dependency updates (patch releases only, same minor line)

| Package | From | To | Why |
|---|---|---|---|
| symfony/http-foundation | 7.4.21 | 7.4.25 | 5 advisories |
| symfony/routing | 7.4.21 | 7.4.24 | host-placeholder path bypass (CVE-2026-118516), URL generation to another host (CVE-2026-133746, CVE-2026-133754) |
| symfony/html-sanitizer | 8.1.8 | 8.1.13 | 4 advisories, incl. meta-refresh URL bypass (CVE-2026-133756) |
| symfony/http-kernel | 7.4.21 | 7.4.25 | 2 advisories, incl. forwarded headers changing asset()/absolute_url() (CVE-2026-133743) |
| symfony/mailer | 7.4.19 | 7.4.24 | STARTTLS injection and require_tls bypass (CVE-2026-133755, CVE-2026-133751) |
| symfony/mime | 7.4.19 | 7.4.24 | email header injection (CVE-2026-45070) |
| league/csv | 9.28.0 | 9.28.1 | CharsetConverter denial of service |
| symfony/yaml (dev) | 8.1.9 | 8.1.13 | parser denial of service (CVE-2026-123792) |
| vite, concurrently/shell-quote, source-map-js (npm) | — | patched | `npm audit fix`, no breaking changes; the production build output is byte-identical |

### Code

- **`config/backup.php` — the app could not boot with the shipped `.env.example`.**
  `BACKUP_ALERT_EMAIL=` is blank in `.env.example`, and `env('BACKUP_ALERT_EMAIL', fallback)` returns the blank string instead of the fallback. The backup package then rejects `''` as an email address during boot, which stops every artisan command and request. The value now falls back with `?:`, so a blank setting uses `CLINIC_CONTACT_EMAIL` as the comment in `.env.example` already promised.

## Reviewed, no change needed

- Raw SQL: none built from user input.
- `{!! !!}` output: JSON-LD built with `json_encode`, icon paths from a fixed map, and article bodies rendered through `ArticleBody::render`, which escapes text before adding markup.
- `shell_exec` in `FetchPexelsVideos` (console only): every argument goes through `escapeshellarg`.
- Rate limiting on booking, contact and token URLs; security headers and CSP covered by `SecurityHardeningTest`.
- No secrets or `.env` files tracked in git.

## After merging

On the server: `composer install --no-dev --optimize-autoloader`, then `php artisan optimize`.
