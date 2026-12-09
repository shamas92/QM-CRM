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

Edit `.env` with your local database name, username, and password. Create the database, then initialize the schema if migrations are available:

```bash
php artisan migrate
npm run build
php artisan serve
```

Open the local URL printed by `php artisan serve`. During frontend development, run `npm run dev` in a second terminal.

## Main areas

- **Defects:** create, list, update, and delete product-defect records
- **Feedback:** view feedback records
- **Resolutions:** view resolution/task records
- **Accounts:** registration and login routes with password hashing
- **Dashboards:** analytics and sales theme pages
- **UI themes:** routes are available under `/light-menu` and `/dark-menu`

Inspect `routes/theme-routes.php`, `app/Http/Controllers/`, `app/Models/`, `database/migrations/`, and `resources/views/` for the implementation. Confirm migrations and authentication/authorization rules before using the app with real data.

## Security

Use `.env.example` as a template and never commit `.env`. Set `APP_DEBUG=false` in production, use unique credentials and application keys, and review access control before exposing account or quality data.
