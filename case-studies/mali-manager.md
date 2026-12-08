# MaliManager

A multi-tenant property, unit and land management SaaS for Kenyan landlords and agencies. One system for occupancy, leases, rent records, maintenance, expenses and reporting, with a separate portal for occupants.

**Status:** in development. Pilot planned for January 2027. No public demo.
**Role:** solo full-stack developer. Product design, data model, Laravel backend, React frontend, AI integration, tests and deployment setup.
**Stack:** Laravel 13, Inertia v3, React 19, TypeScript, Tailwind CSS 4, MySQL, Prism, Pest.

## The problem

Small property managers in Kenya often run on spreadsheets, WhatsApp groups and a pile of M-Pesa messages. The property, the lease, the money and the repair request live in different places, so nobody has one reliable view.

MaliManager keeps the asset, the occupant, the agreement and the work order in one tenant-scoped system.

## What I built

- **Organisations and access.** A subdomain per organisation, property-scoped dashboards, staff sub-roles and per-property delegation.
- **Assets.** Properties, units and land parcels, including bulk unit creation, photos and occupancy status.
- **Occupants and leases.** Occupant records linked to a central person record, move-in and move-out, leases with rent changes, deposits and additional charges. Agreement templates support merge fields and print to PDF.
- **Maintenance.** Staff and occupants raise requests with photos. Requests move through open, assigned, in progress, resolved and closed.
- **Inspections.** Up to ten photos per inspection and an AI-generated condition report using vision input.
- **Money.** Expenses against a property or land parcel, receipts, recurring expenses, owner statements and payouts.
- **Reporting.** Occupancy, lease pipeline, expenses and maintenance reports with date ranges, CSV export and print-to-PDF.
- **AI reporting.** A bring-your-own-key assistant over organisation data, with per-user limits, feature allow-lists and usage logs.
- **Platform administration.** Organisation provisioning, plans, subscription payments, operating expenses, analytics and impersonation.
- **Account security.** Two-factor authentication, passkeys, Google login, email OTP, global search and an audit log.

## Screenshots

![MaliManager login page](../assets/mali-manager/login.png)

![Organisation overview](../assets/mali-manager/overview.png)

![Property dashboard](../assets/mali-manager/property-dashboard.png)

![Lease register](../assets/mali-manager/leases.png)

![Reports and exports](../assets/mali-manager/reports.png)

<img src="../assets/mali-manager/mobile-overview.png" width="320" alt="MaliManager on a mobile screen">

## Architecture

```mermaid
flowchart LR
  Browser[React 19 + Inertia] --> Laravel[Laravel 13]
  Laravel --> MySQL[(MySQL)]
  Laravel --> Media[(Media storage)]
  Laravel --> AI[Prism / AI providers]
  Laravel --> Mail[Mail and notifications]
```

- `stancl/tenancy` in single-database mode. The current organisation is resolved from the subdomain.
- `spatie/laravel-permission` for platform roles, organisation sub-roles and sub-permissions.
- `spatie/laravel-medialibrary` for property, inspection and expense media.
- `spatie/laravel-activitylog` for the audit trail.
- Laravel Fortify, Socialite and Wayfinder.
- Prism PHP for the AI features.
- Pest, Pint and Larastan.

## Decisions

### 1. Single-database tenancy

Every tenant table carries a `tenant_id` and a `BelongsToTenant` scope. The organisation is resolved from the subdomain, and reads and writes are scoped from that context.

This keeps migrations, backups and cross-tenant platform reporting simple. A dedicated database per enterprise customer remains possible later. The trade-off is that every query must be scoped, so isolation is covered by tests rather than assumed.

### 2. The property is the context

Property routes are scoped by the asset, for example `/{property}/dashboard`, `/{property}/leases` and `/{property}/occupants`. A manager does not carry a "current property" in session state, and a link always opens the same asset.

That decision shapes the navigation, permissions and delegation model. It also makes property-level reporting straightforward because the route already carries the scope.

### 3. AI is optional and cost-controlled

The AI assistant uses keys owned by the organisation or the user, not a platform-wide key. Keys are encrypted, features are allow-listed per organisation and per role, and token usage is metered against a monthly limit.

That lets the product ship AI features without turning them into a fixed cost for every tenant, and it gives an organisation a clear switch when it does not want the feature.

## Status and limits

- Pilot planned for January 2027.
- M-Pesa, Paystack and Stripe SDKs are installed, but the payment flows are not wired yet.
- The public listing API is planned, not built.
- In-app notifications are partial and SMS is not built.
- The test suite has 126 feature test files covering tenant isolation, permissions, provisioning, leases, maintenance, reports and the AI layer.
- There is no public demo. A walkthrough can be arranged.

## Source

The source code is private. A walkthrough or temporary repository access can be arranged.

- Email: kelvinramsiel@gmail.com
- LinkedIn: [linkedin.com/in/kelvin-mwangi-wanjohi](https://www.linkedin.com/in/kelvin-mwangi-wanjohi)
