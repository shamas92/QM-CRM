# QM-CRM — Quality Management CRM

A Laravel 9 web application for quality-management workflows. The code includes screens and models for product defects, feedback, and resolutions, plus account registration/login flows and dashboard pages. Its controllers and routes indicate an in-progress application rather than a fully documented, production-ready CRM.

> **Status:** in-progress legacy application. Do not deploy as-is or use with real data until authentication, authorization, dependency updates, and domain migrations have been completed and reviewed.

![QM-CRM defect workflow](docs/images/qm-crm-defects.jpg)

## Stack

- PHP 8.0.2+
- Laravel 9
- MySQL (configured through Laravel environment variables)
- Vite, Bootstrap 5, Sass

## Local setup

Requirements: PHP and Composer, Node.js and npm, and a local MySQL database.

```bash
git clone https://github.com/shamas92/QM-CRM.git
cd QM-CRM
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Edit `.env` with your local database name, username, and password. Create that database in MySQL first, then run the migrations:

```bash
php artisan migrate
npm run build
php artisan serve
```

Open the local URL printed by `php artisan serve`. During frontend development, run `npm run dev` in a second terminal.

Note what `php artisan migrate` does and does not do here: the repository only contains Laravel's default migrations (users, password resets, failed jobs, personal access tokens). There are no migrations for the defect, feedback, or resolution tables, so those screens need tables that this repository does not create. See "Known limits" below.

## Main areas

- **Defects:** create, list, update, and delete product-defect records
- **Feedback:** view feedback records
- **Resolutions:** view resolution/task records
- **Accounts:** registration and login routes with password hashing
- **Dashboards:** analytics and sales theme pages
- **UI themes:** routes are available under `/light-menu` and `/dark-menu`

Inspect `routes/theme-routes.php`, `app/Http/Controllers/`, `app/Models/`, `database/migrations/`, and `resources/views/` for the implementation. Confirm migrations and authentication/authorization rules before using the app with real data.

## Known limits

Verified against the code in this repository:

- **No domain migrations.** `database/migrations/` contains only the four default Laravel migrations. The `defect`, `feedback`, and `resolution` models have no migrations, so a fresh database cannot serve those screens until the tables are created by hand. Their exact schema is not recorded in this repository.
- **Signup is broken on a fresh database.** Registration validates and writes a `phone` column (`app/Http/Controllers/userController.php`), but the users migration does not create one.
- **Almost no route protection.** Apart from Laravel's default Sanctum `/user` API route, only one web route uses the `auth` middleware; the defect, feedback, and resolution routes do not. Do not expose this app publicly as-is.
- **Tests are placeholders.** `tests/` contains only Laravel's default `ExampleTest` files; there are no tests for the defect, feedback, resolution, or account flows.
- **Dependencies are old.** Laravel 9 and the pinned packages in `composer.lock` / `package-lock.json` have not been updated; expect known-vulnerability warnings from Composer and npm audits.

## Security

Use `.env.example` as a template and never commit `.env`. Set `APP_DEBUG=false` in production, use unique credentials and application keys, and review access control before exposing account or quality data.
