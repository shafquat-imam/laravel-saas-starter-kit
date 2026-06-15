<div align="center">

# Laravel SaaS Starter Kit

**Production-ready Laravel 11 boilerplate for multi-tenant
SaaS applications — multi-tenancy, Stripe billing, RBAC,
Filament admin, and CI/CD out of the box.**

[![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?style=flat&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=flat&logo=php&logoColor=white)](https://php.net)
[![Stars](https://img.shields.io/github/stars/shafquatimam/laravel-saas-starter-kit?style=flat)](https://github.com/shafquatimam/laravel-saas-starter-kit)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Stop re-building the same SaaS foundation every time.**

[Documentation](https://yourname.dev/saas-kit-docs) ·
[Demo](https://kit-demo.yourname.dev) ·
[Report a Bug](issues/new)

</div>

---

## Why This Exists

Every SaaS project I've built starts with the same 4–6 weeks
of boilerplate work: multi-tenancy setup, Stripe billing,
permission system, admin panel. This kit skips all of that.

Ship your core product on day one.

## What's Included

### Multi-tenancy
- `stancl/tenancy` configured and ready
- Subdomain or domain-based tenant identification
- Separate database per tenant (or shared, your choice)
- Tenant-aware queues and scheduled tasks

### Billing (Stripe)
- Monthly and annual subscription plans
- Per-seat billing support
- Trial periods
- Usage-based billing hooks
- Webhook handler for all critical events
- Billing portal (Stripe-hosted)

### Authentication & RBAC
- Laravel Breeze base (swap for Fortify if needed)
- Spatie Laravel Permission — roles and permissions
- 3 default roles: Super Admin, Admin, Member
- Middleware for role/permission gates

### Admin Panel
- Filament 3 — manage tenants, plans, users
- Impersonation — log in as any tenant for support
- Usage analytics per tenant

### DevOps
- GitHub Actions CI — test on every PR
- Laravel Forge deploy script (ready to paste)
- `.env.example` with all keys documented
- Docker Compose for local development

## Quick Start

```bash
git clone https://github.com/shafquatimam/laravel-saas-starter-kit.git
cd laravel-saas-starter-kit

composer install && npm install
cp .env.example .env
php artisan key:generate

# Add Stripe keys to .env, then:
php artisan migrate --seed
php artisan stripe:sync-plans   # push plans to Stripe

npm run dev && php artisan serve
```

## Directory Structure (key additions)

## Plans & Pricing

Default plans (edit in `config/plans.php`):

| Plan | Price | Seats | Storage |
|---|---|---|---|
| Starter | $29/mo | 5 | 5 GB |
| Pro | $79/mo | 25 | 25 GB |
| Enterprise | Custom | Unlimited | Custom |

## Contributing

PRs welcome. Please open an issue first for major changes.

---

**Built and maintained by [Shafquat Imam](https://yourname.dev)**
Senior Laravel Developer · [Hire me for your SaaS project](https://yourname.dev/contact)
