# Server Requirements

screeenly is a [Laravel 13](https://laravel.com) application. You need the following to run it:

- PHP 8.5 or newer
- [Composer](https://getcomposer.org) 2
- MySQL, PostgreSQL or SQLite
- Shell access
- Node.js 22 or newer and npm
- Chrome for Puppeteer

screenshots are created with [Browsershot](https://github.com/spatie/browsershot), which drives Chrome through Puppeteer. Check the [Browsershot requirements](https://spatie.be/docs/browsershot/v5/requirements) for the system libraries Chrome needs on your distribution.

After `npm ci` has installed Puppeteer, download the Chrome build screeenly uses:

```shell
npx puppeteer browsers install chrome-headless-shell
```

Puppeteer 24 doesn't ship Chrome with the npm package, so this step is required. The CI workflow of the repository does the same.

If you can't run Chrome on your server, screeenly can create screenshots on AWS Lambda instead. See [Screenshots on AWS Lambda](#screenshots-on-aws-lambda).

--------------------

# Installation

## Get the code

Clone the repository and install the PHP and Node dependencies.

```shell
cd /path/to/web/server
git clone https://github.com/stefanzweifel/screeenly.git .
composer install --no-dev --optimize-autoloader
npm ci
npx puppeteer browsers install chrome-headless-shell
```

The compiled CSS and JavaScript files are committed to the repository. You only need to build them again if you change files in `resources/js` or `resources/sass` (see [Build the frontend assets](#build-the-frontend-assets)).

## Initial setup and configuration

All configuration options are stored in an `.env` file. Copy the example file and adjust it to your needs.

```shell
cp .env.example .env
php artisan key:generate
```

The following settings matter most:

| Variable | Description |
| -------- | ----------- |
| `APP_URL` | The public URL of your installation. URLs in API responses are built from this value, so use `https://…` if you serve the app over HTTPS. |
| `DB_*` | Database connection. Set `DB_CONNECTION` to `mysql`, `pgsql` or `sqlite`. |
| `MAIL_*` | Valid mail credentials are needed for the password-reset flow. Use `MAIL_SCHEME=smtps` for implicit TLS (port 465). Leave it empty for STARTTLS (port 587). |
| `GITHUB_CLIENT_ID`, `GITHUB_SECRET`, `GITHUB_REDIRECT_URL` | Credentials of a [GitHub OAuth application](https://github.com/settings/applications/new). Users can sign in with GitHub. |
| `SCREEENLY_DISK` | The filesystem disk where screenshots are stored. Defaults to `public`. Use `s3` to store them in an AWS S3 bucket. |
| `SCREEENLY_DISABLE_SANDBOX` | Set to `true` to start Chrome without its sandbox. Needed on some hosts, for example when Chrome runs as root. [More information](https://github.com/stefanzweifel/screeenly/issues/174#issuecomment-423438612) |
| `SCREEENLY_USE_AWS_LAMBDA_BROWSER` | Set to `true` to create screenshots on AWS Lambda. |
| `SESSION_SECURE_COOKIE` | Set to `true` when the app is served over HTTPS. |

Older names such as `CACHE_DRIVER` and `FILESYSTEM_DRIVER` still work, but the current names are `CACHE_STORE` and `FILESYSTEM_DISK`. `BROADCAST_DRIVER` and `MAIL_ENCRYPTION` are no longer used.

### Migrate your database

screeenly stores its data in a database. After defining the database connection in your `.env` file, migrate the database:

```shell
php artisan migrate --force
```

### Link the public storage

With `SCREEENLY_DISK=public`, screenshots are served from `storage/app/public`. Link that folder to `public/storage`:

```shell
php artisan storage:link
```

### Run the scheduler

Screenshots are deleted from the server one hour after their creation. The command `screeenly:cleanup` does this and the scheduler runs it every hour. Add the following cron entry so the scheduler runs:

```
* * * * * cd /path/to/web/server && php artisan schedule:run >> /dev/null 2>&1
```

### Optimize for production

```shell
php artisan optimize
```

Run it again after each deployment, and reload PHP-FPM.

## Screenshots on AWS Lambda

screeenly can run Chrome on AWS Lambda through [Sidecar](https://hammerstone.dev/sidecar/docs/main/overview) and [`wnx/sidecar-browsershot`](https://github.com/stefanzweifel/sidecar-browsershot). In that case the server doesn't need Chrome.

1. Follow the [Sidecar setup guide](https://hammerstone.dev/sidecar/docs/main/configuration) to create the AWS credentials, the S3 artifact bucket and the execution role.
2. Set the values in `.env`:

   ```
   SCREEENLY_USE_AWS_LAMBDA_BROWSER=true
   SIDECAR_ACCESS_KEY_ID=
   SIDECAR_SECRET_ACCESS_KEY=
   SIDECAR_REGION=
   SIDECAR_ARTIFACT_BUCKET_NAME=
   SIDECAR_EXECUTION_ROLE=
   ```
3. Deploy the Lambda function:

   ```shell
   php artisan sidecar:deploy --activate
   ```

Run `sidecar:deploy --activate` again after you update `wnx/sidecar-browsershot`.

## Build the frontend assets

screeenly uses [Laravel Mix](https://laravel-mix.com) (webpack) to build its CSS and JavaScript. You need this only when you change files in `resources/js` or `resources/sass`. The built files in `public/css`, `public/js` and `public/mix-manifest.json` are committed, so commit them after a rebuild.

```shell
npm run dev      # build without minification, for local development
npm run watch    # rebuild on every file change
npm run build    # minified build for production (npm run prod does the same)
```

## Run the tests

```shell
vendor/bin/phpunit
```

The tests use an in-memory SQLite database and a fake browser, so they don't need Chrome. Format the PHP code with `composer format` before you commit.
