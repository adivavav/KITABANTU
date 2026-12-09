# KITABANTU
<img width="1920" height="1080" alt="kitabantu-clean" src="https://github.com/user-attachments/assets/6632fe66-509f-4aaa-9ac9-bdf6f85f0a42" />
KITABANTU is a Laravel donation platform. Donors can browse campaigns and review their donations. The admin dashboard is used to manage campaigns, donors, and payment records.

## Key Features

- Donation Programs
- Donation History
- User Management
- Admin Dashboard

## Technology Stack

Laravel 12 · PHP 8.2+ · MySQL · Blade

## Screens and navigation

The donor and administrator flows have separate controllers. UserProgramDonasiController handles the donor-facing program flow. DashboardController belongs to the admin interface. The banner is a conceptual illustration.

## Data storage

The MySQL migrations in `database/migrations/` define donation programs, donors, donation records, payment methods, and payment transactions.

## Run locally

Use PHP 8.2 compatible with composer.json, Composer and a fresh local MySQL database. Run `composer install`, copy `.env.example` to a local `.env` if present, configure the database, then run `php artisan key:generate`, `php artisan migrate` and `php artisan serve`. Install frontend dependencies and run the asset build if the selected view uses Vite.

## User Flow

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart TD
    A["Browse donation programs"] --> B["Open a program"]
    B --> C["Submit donation and select a payment method"]
    C --> D["Review donation history or receipt"]
    E["Admin signs in"] --> F["Open dashboard"]
    F --> G["Manage programs and review donations"]
```

## Core Donation ERD

This view covers the core foreign keys declared by the donation migrations.

```mermaid
%%{init: {"theme": "neutral"}}%%
erDiagram
    ADMIN ||--o{ PROGRAM_DONASI : manages
    PROGRAM_DONASI ||--o{ DONASI : receives
    DONATUR ||--o{ DONASI : makes
    METODE_PEMBAYARAN ||--o{ DONASI : selected_for
    DONASI ||--o{ TRANSAKSI_PEMBAYARAN : records
    DONASI ||--o{ KOMENTAR_DONASI : receives
```
