# Placement Job Portal

A Job and Application Tracker Portal built using Laravel, Vue.js, Inertia.js, and Tailwind CSS.

This project is being developed as part of a Full-Stack Web Development Internship.

## Tech Stack

| Technology | Version |
|---|---|
| PHP | 8.3.38 |
| Laravel | 13.50.0 |
| Vue.js | 3 |
| Inertia.js | Laravel integration |
| Tailwind CSS | As configured in package.json |
| Node.js | 22.24.0 |
| npm | 10.9.9 |
| Composer | 2.10.3 |
| MySQL | 8.4.3 |

## Requirements

Before setting up the project, install:

- PHP 8.3 or higher
- Composer
- Node.js and npm
- MySQL 8.4
- Git

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/JIBRANKHALILSHAIKH/placement-job-portal.git
cd placement-job-portal
```

### 2. Install PHP dependencies

```bash
composer install
```

### 3. Install JavaScript dependencies

```bash
npm install
```

### 4. Configure environment

Create your local environment file:

```bash
copy .env.example .env
```

Generate the application key:

```bash
php artisan key:generate
```

### 5. Configure MySQL database

Create a MySQL database named:

`placement_job_portal`

Update the following settings in your `.env` file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=placement_job_portal
DB_USERNAME=root
DB_PASSWORD=
```

Use your own MySQL credentials if they differ.

### 6. Run database migrations

```bash
php artisan config:clear
php artisan migrate
```

### 7. Build frontend assets

```bash
npm run build
```

### 8. Start the Laravel development server

```bash
php artisan serve
```

Open the application in your browser:

`http://127.0.0.1:8000`

## Git Branching Strategy

This project uses the following branches:

- `main` – Main project branch.
- `develop` – Development integration branch.
- `feat/w1-project-bootstrap` – Week 1 project bootstrap feature branch.

## Security Notes

- Never commit your `.env` file.
- Never expose application keys or database passwords.
- The `vendor/` and `node_modules/` directories are excluded through `.gitignore`.

## Project Status

**Week 1 – Project Bootstrap**

- Laravel and Vue starter kit configured.
- MySQL database connected.
- Database migrations executed successfully.
- Git repository and branching workflow initialized.
- Project setup documentation in progress.

## Author

Developed as part of a Full-Stack Web Development Internship.
