<img width="1581" height="786" alt="CertCore" src="https://github.com/user-attachments/assets/ad587083-ed03-44b5-a400-799f3c046701" />

# CertCore

CertCore is a Laravel SaaS for SSL certificate generation and management. It includes registration, login, subscription plans, Paystack checkout plumbing, domain ownership verification, certificate file storage/downloads, manual renewal, expiry reminder logging, and an admin dashboard.

## Local Development

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

Default seeded admin for non-production environments:

- Email: `admin@certcore.test`
- Password: `password`

Production seeding does not create default credentials. Set these before running
`php artisan db:seed` if you want the seeder to create the first admin:

```env
CERTCORE_ADMIN_NAME="CertCore Admin"
CERTCORE_ADMIN_EMAIL=admin@example.com
CERTCORE_ADMIN_PASSWORD=change-this-long-password
```

## ACME / Let’s Encrypt

The ACME integration is intentionally modular:

- `ACME_DRIVER=local` creates local development certificates after HTTP-01 verification.
- `ACME_DRIVER=yaac` uses `afosto/yaac` for Let’s Encrypt staging/live orders.

Use staging first:

```env
LETSENCRYPT_MODE=staging
LETSENCRYPT_ACCOUNT_EMAIL=admin@example.com
ACME_DRIVER=yaac
```

Only switch to `LETSENCRYPT_MODE=live` after the HTTP-01 challenge flow is confirmed on public domains.

## Paystack

Set these in production:

```env
PAYSTACK_PUBLIC_KEY=
PAYSTACK_SECRET_KEY=
PAYSTACK_CALLBACK_URL=https://your-domain.com/billing/callback/paystack
```

The checkout flow initializes a transaction, verifies the callback server-side, stores a payment record, and activates the selected plan. Paystack webhooks are accepted only when the `x-paystack-signature` HMAC matches `PAYSTACK_SECRET_KEY`.

## Queues and Scheduler

Run a worker:

```bash
php artisan queue:work
```

Install the scheduler cron:

```cron
* * * * * cd /path/to/certcore && php artisan schedule:run >> /dev/null 2>&1
```

The scheduled expiry command sends reminder notifications and records notification logs for certificates expiring in 30, 14, and 7 days.

## Production Readiness Check

Before going live, run:

```bash
php artisan certcore:production-check
```

The command expects production-safe configuration:

- `APP_ENV=production`
- `APP_DEBUG=false`
- HTTPS `APP_URL`
- `ACME_DRIVER=yaac`
- `LETSENCRYPT_ACCOUNT_EMAIL` set
- certificate encryption enabled
- Paystack keys and HTTPS callback URL set
- real mail driver configured
- non-sync queue driver configured

Production certificate issuance refuses the local ACME driver. Paid checkout also refuses to auto-complete when `PAYSTACK_SECRET_KEY` is missing in production.

## Deployment Notes

For VPS/Nginx, point the web root to `public`, enable HTTPS, run migrations, set storage permissions, and keep queues/scheduler under Supervisor or systemd.

For cPanel, upload the app outside `public_html`, copy the contents of `public` into `public_html`, update `public_html/index.php` paths to the app folder, then configure cron and environment variables.

Private keys are encrypted before storage when `CERTIFICATE_ENCRYPTION=true`. Do not expose `storage/app/certificates` publicly.
