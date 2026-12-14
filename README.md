## Oliver Transport

A booking platform for a scheduled intercity shuttle service between Montreal and Toronto. Passengers search trips, choose their seats and book online. Drivers (riders) see their trip manifests, and fares are settled in cash.

### Features

**Passengers**
- Trip search by route, date and stops
- Segment-based seat availability, so a seat can be booked for part of a route
- Manual seat selection on a seat map
- Booking management from a passenger dashboard
- Registration and login with email, plus Google sign-in through Laravel Socialite

**Pricing and coupons**
- Configurable per-trip fares
- Coupon codes with validation and usage tracking

**Payments**
- Cash payment tracking for bookings

**Rider (driver) panel**
- Rider dashboard
- Trip manifests with passenger lists

**Operator**
- Operator dashboard

**Website**
- Home, about, services, FAQ and contact pages
- English and French interface

### Tech stack

- PHP 8.3+, Laravel 13
- Laravel Socialite (Google)
- Blade, Tailwind CSS 4, Vite
- MySQL
- Service layer architecture (`app/Services`) for booking, seats, pricing, coupons, payments and trips

### Getting started

Requirements: PHP 8.3 or newer, Composer, Node.js and npm, MySQL.

```bash
git clone https://github.com/gm-zesan/oliver-transport.git
cd oliver-transport
composer setup
```

The `composer setup` script installs dependencies, creates `.env` from `.env.example`, generates the application key, runs migrations and builds the frontend assets.

Set your database and Google OAuth values in `.env`, then load the sample data (locations, routes, schedules, vehicles, pricing and coupons):

```bash
php artisan db:seed
```

Start the development server:

```bash
composer dev
```

### Tests

```bash
composer test
```

### Documentation

The `docs/` folder contains the project scope, requirements, architecture, database design, booking and seat workflows, architecture decision records and a deployment guide.
