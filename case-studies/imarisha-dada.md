# Imarisha Dada

The live website and admin platform for Imarisha Dada, a community organisation supporting girls and adolescent mothers in Kibera.

**Live:** [imarishadada.org](https://www.imarishadada.org)
**Role:** full-stack developer. Built the public site, the admin platform and the payment plumbing.
**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS 4, Supabase, next-intl, Resend, M-Pesa Daraja, Vercel.

## The problem

A young organisation needed more than a brochure site. It needed a credible public presence, a way to publish stories and financial information without a developer, and a donation path that could grow into a real payment integration.

The content also had to be honest. The organisation was early, and it did not want a site that claimed controls, reports or payment rails it did not have.

## What I built

- **Public site.** Programmes, impact, stories, news, annual report, team, partners, FAQs, contact, volunteer sign-up and transparency pages.
- **Admin platform.** Content management for posts, stories, team, partners, FAQs, thematic areas and page sections.
- **Donations.** A server-validated donation intent, a pending donation record, and a payment adapter interface for M-Pesa, card and bank rails. The mock adapter is development-only; production refuses to pretend a charge succeeded.
- **M-Pesa callback.** Signature verification, idempotency on the provider event and reference, and a ledger write that does not trust the client.
- **Roles and access.** Invite-based staff onboarding, role-scoped admin access and Supabase row-level security.
- **Transparency.** Financial records, donation statistics and a public page that states what the organisation has not yet put in place.
- **Localisation.** `next-intl` routing and message files, with English live and the structure ready for more locales.
- **Email.** Resend for contact, volunteer and staff notifications.

## Screenshots

![Imarisha Dada home page](../assets/imarisha-dada/home.png)

![Programmes page](../assets/imarisha-dada/programmes.png)

![Impact page](../assets/imarisha-dada/impact.png)

![Transparency page](../assets/imarisha-dada/transparency.png)

<img src="../assets/imarisha-dada/mobile-home.png" width="320" alt="Imarisha Dada on a mobile screen">

## Architecture

```mermaid
flowchart LR
  Browser[Next.js 16 on Vercel] --> Supabase[(Supabase Postgres, Auth, Storage)]
  Browser --> Routes[Next.js route handlers]
  Routes --> Mpesa[M-Pesa Daraja callback]
  Routes --> Resend[Resend email]
  Supabase --> RLS[Row-level security]
```

- Supabase for Postgres, authentication, storage and row-level security.
- `next-intl` for localisation and locale-prefixed routes.
- Resend for transactional email.
- Vercel for hosting, analytics and speed insights.
- Vitest for unit tests and Playwright for the end-to-end smoke test.

## Decisions

### 1. No fake payment success

The easiest way to ship a donation page is to show a thank-you screen and sort the money out later. This code does the opposite. If no adapter can complete a charge, the page says payments are not configured instead of accepting a donation it cannot process.

The payment adapter is an interface. The mock adapter is allowed only in development, and the production adapter refuses to complete a charge until a real provider is configured. Adding Daraja or Stripe later is an adapter implementation, not a rewrite of the donation flow.

### 2. The server decides the amount

The donation amount is derived on the server when the intent is created. The M-Pesa callback records the provider amount for audit, but it is not the source of truth for what was owed.

The callback verifies its signature before writing anything, and it is idempotent on `(provider, event, provider_ref)`. Safaricom retries callbacks, so the same event arriving twice must not double-charge or throw. A unique index rejects the duplicate, and the handler treats that rejection as success because the donor has already paid.

### 3. Transparency is a product surface

The transparency page is not a PDF bolted onto the site. It is a structured page that states where the money goes, what the organisation cannot measure yet, and which controls are not in place. That made the admin financial records and the public page part of the same model.

It also set the tone for the build: say what is true, including the gaps.

## Results

- The site is live at [imarishadada.org](https://www.imarishadada.org).
- The organisation reports 26 adolescent mothers back in school and 23 young women who started businesses in 2024-26. These are the organisation's figures, not a software metric.
- 48 test files, including row-level security integration tests, money handling, the M-Pesa callback and a Playwright smoke test.
- Online donations are built but not live. Daraja approval and production credentials are still pending.

## Limits

- Online donations are not live yet.
- The interface is English only. The `next-intl` structure is ready for more locales.
- The admin area depends on Supabase service-role access and must only run server-side.
- Content and financial figures are maintained by the organisation, not generated automatically.

## Source

The source code is private. The organisation owns its brand, content and photographs. A walkthrough or temporary repository access can be arranged with the organisation's permission.

- Email: kelvinramsiel@gmail.com
- LinkedIn: [linkedin.com/in/kelvin-mwangi-wanjohi](https://www.linkedin.com/in/kelvin-mwangi-wanjohi)
