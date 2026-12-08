# Pelek Properties

A property website and management platform for a Nairobi real estate agency. The public side covers sales, rentals, commercial space and short stays; the admin side runs listings, bookings, tenants, contracts, maintenance, valuations and financial reporting.

**Client site:** currently offline while the certificate is renewed.
**Source:** [github.com/mwasobaddy/Pelek-Properties](https://github.com/mwasobaddy/Pelek-Properties)
**Role:** full-stack developer. Delivered the platform and the client-owned deployment.
**Stack:** Laravel 12, PHP 8.2, Livewire 3 with Volt and Flux, Tailwind CSS 4, MySQL, Pest.

## The problem

A Nairobi agency was running sales, rentals, short stays and commercial listings across separate spreadsheets, WhatsApp threads and a public site that could not manage itself. The team needed one place to publish a listing, take a booking enquiry, track a tenant, record maintenance and see the financial picture.

Pelek Properties puts the public catalogue and the back office on one property model.

## What I built

- **Public listings.** Sale, rent, short-stay and commercial listings with search, filters, featured properties and individual detail pages.
- **Property detail.** Image galleries, pricing, amenities, location, enquiry actions and WhatsApp contact.
- **Bookings.** A viewing and short-stay booking flow for Airbnb-style properties.
- **Services.** Property management and valuation pages, with valuation requests.
- **Content.** Blog, about, contact and legal pages, with SEO metadata, structured data and a sitemap.
- **Admin listings.** Property CRUD, ordered image galleries, featured images and commercial fields.
- **Operations.** Bookings, viewing appointments, tenants, management contracts, maintenance and financial records.
- **Reporting.** Occupancy analytics, financial reports and valuation records.
- **Access control.** Users, roles and permissions, with an audit trail.

## Screenshots

![Pelek Properties home page](../assets/pelek/home.png)

*The public home page. The listing counts and search results come from a local seeded build.*

![Pelek Properties listing grid](../assets/pelek/properties.png)

*The listing grid, with sale, rent, short-stay and commercial categories.*

![Pelek Properties detail page](../assets/pelek/detail.png)

*A property detail page with the gallery, price and enquiry actions.*

![Pelek Properties admin dashboard](../assets/pelek/admin-dashboard.png)

*The admin dashboard from the seeded demo. Revenue, occupancy and activity figures are synthetic.*

## Architecture

```mermaid
flowchart LR
  Browser[Livewire 3 + Volt + Flux] --> Laravel[Laravel 12]
  Laravel --> DB[(MySQL)]
  Laravel --> Images[Intervention Image + responsive WebP]
  Laravel --> SEO[SEO tools + sitemap]
  Laravel --> Permissions[spatie permission]
```

- `spatie/laravel-permission` for roles and per-module permissions.
- `intervention/image` for property image processing.
- `artesaos/seotools` and `spatie/laravel-sitemap` for metadata and the sitemap.
- Livewire 3 with Volt and Flux for the public site and the admin.
- Pest for the test suite.

## Decisions

### 1. One property model, type-specific services

Sale, rental, short-stay and commercial listings share one `properties` table with a `listing_type` and the fields each type needs. Search, sale, rental, commercial, valuation, analytics and SEO rules sit in service classes instead of spreading through controllers.

That keeps one search index and one admin screen for every listing. The trade-off is a wide table, which is easier to query and reason about than four parallel listing systems.

### 2. Server-driven UI with Livewire

The public site and the admin are built with Livewire, Volt and Flux rather than a separate SPA. Forms, filters, tables and approvals stay in PHP, with small islands of browser state where they are needed.

That keeps the admin workflows fast to build and the deployment simple: one Laravel application, one asset build, one permission model. The trade-off is less client-side interactivity than a full SPA for highly dynamic screens.

### 3. Images and SEO are part of the product

Property images are stored on a dedicated disk, resized into responsive variants and served as WebP where the browser supports it. Listings carry SEO metadata and structured data, and the sitemap is generated from the published content.

For a property agency, the listing photo and the search result are the product. The trade-off is more work at upload time and more storage, but the public pages stay fast and legible.

## Status and limits

- The client deployment covers 150+ active listings.
- The client domain is offline while the certificate is renewed, so there is no live link here.
- The screenshots come from a local seeded build. Names, prices and listing photography are demo data.
- The test suite has 9 feature test files, mostly authentication, settings and dashboard coverage. Property search, bookings, valuations and financial reporting are not yet covered.
- Some market analysis screens are marked as coming soon.
- The marketing site and the admin share one codebase, which keeps deployment simple but couples public and internal routes.

## Source and contact

The source is public at [github.com/mwasobaddy/Pelek-Properties](https://github.com/mwasobaddy/Pelek-Properties). Published with the client's permission.

- Email: kelvinramsiel@gmail.com
- LinkedIn: [linkedin.com/in/kelvin-mwangi-wanjohi](https://www.linkedin.com/in/kelvin-mwangi-wanjohi)
