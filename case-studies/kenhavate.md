# KeNHAVATE

KeNHA's idea and innovation platform. Staff submit ideas, reviewers classify and score them, and promising ideas move into collaboration, change requests and intellectual property protection.

**Status:** the original v1 launched in September 2023. The Laravel and React rebuild is complete but not deployed, because KeNHA restricted third-party hosting after v1.
**Source:** [github.com/mwasobaddy/KeNHAVATE-Remastered](https://github.com/mwasobaddy/KeNHAVATE-Remastered)
**Role:** built and launched v1 solo, then rebuilt the platform in Laravel and React.
**Stack:** Laravel 13, PHP 8.4, Inertia v3, React 19, TypeScript, Tailwind CSS 4, MySQL, Fortify, Socialite, Reverb, Resend, spatie permission, Pest.

## The problem

A large public authority receives good ideas from staff, but the path from a submitted idea to a reviewed, protected and funded project is usually informal. Ideas arrive by email or in meetings, feedback is inconsistent, and the history of who reviewed what is hard to reconstruct.

KeNHAVATE gives the programme a structured lifecycle: submit, classify, review, decide, collaborate, protect and track.

## What I built

- **Idea lifecycle.** Draft, submit, classify, assign reviewers, review, decide, track progress, request a revision and resubmit.
- **Collaboration.** Staff ask to join an idea or work with its owner. Requests are approved or rejected with a record of the decision.
- **Change requests.** Proposed edits to an idea are reviewed separately, then approved, rejected or hidden without overwriting the original.
- **Intellectual property.** IP documents and rights are attached to an idea, alongside supporting documents and invitations.
- **Points and leaderboard.** Submissions, reviews and other contributions earn points. Every movement is kept as a transaction.
- **Access.** Email OTP, Google sign-in, onboarding, terms acceptance, roles and permissions.
- **Administration.** Directorates, departments, regions, idea categories, classifications, contract types and point values are configurable.
- **Support and audit.** Bug reports with attachments, a review queue and an audit log for sensitive actions.
- **Public pages.** Landing page and a how-it-works page for staff who have not signed in.

## Results from v1

- Launched in September 2023 by Cabinet Secretary Kipchumba Murkomen.
- More than 100 registered users.
- 15 reviewed ideas.
- One challenge with more than 10 participants.
- The remastered build is complete but not deployed. These are v1 programme results, not metrics from the rebuild.

## Screenshots

![KeNHAVATE home page](../assets/kenhavate/home.png)

*The public landing page.*

![Explore Ideas](../assets/kenhavate/explore.png)

*Explore Ideas. The seeded demo ideas and names are fictional.*

![Idea detail](../assets/kenhavate/idea-detail.png)

*An idea detail page with the problem, proposed solution and cost-benefit analysis. Demo data.*

![Dashboard](../assets/kenhavate/dashboard.png)

*The signed-in dashboard, with points and recent transactions. Demo data.*

![Leaderboard](../assets/kenhavate/leaderboard.png)

*The leaderboard, built from point transactions. Demo data.*

## Architecture

```mermaid
flowchart LR
  Browser[Inertia v3 + React 19] --> Laravel[Laravel 13]
  Laravel --> DB[(MySQL)]
  Laravel --> Mail[Resend OTP and mail]
  Laravel --> Reverb[Reverb websockets]
  Laravel --> Permissions[spatie permission]
```

- Laravel 13, PHP 8.4, MySQL.
- Inertia v3, React 19, TypeScript, Tailwind CSS 4.
- Laravel Fortify, Socialite, Sanctum, Reverb and Wayfinder.
- Resend for email, including OTP delivery.
- `spatie/laravel-permission` for roles and permissions.
- Radix UI and Headless UI components.
- Pest, Pint and ESLint.

## Decisions

### 1. Separate records, not overwritten fields

Reviews, collaboration requests and change requests are first-class records with their own status and reviewer. An approved change does not erase what the idea said before.

That costs a little more schema, but it gives the authority a readable history of who proposed what, who approved it and when. For an innovation programme, that history is the point.

### 2. Points are a ledger, not a counter

Submissions, reviews and other contributions write a point transaction. The leaderboard is built from those transactions rather than from a mutable total on the user record.

That makes the leaderboard auditable and lets the programme change point values without rewriting history. The trade-off is an extra table and a little more work when a contribution is reversed.

### 3. Staff sign-in without passwords

Staff sign in with an email one-time code or Google. Onboarding and terms acceptance are part of the first login. Roles and permissions decide what each person can see and do.

Removing passwords reduces the support burden and the risk of reused credentials. The trade-off is a dependency on working mail delivery and Google OAuth in production.

## Limits

- No public demo. The rebuild is not hosted.
- OTP sign-in needs working mail credentials.
- Reverb needs a separate websocket process in production.
- The platform was written for KeNHA's internal structure, so the seeded directorates, departments and roles are specific to that organisation.
- The remastered build has not been deployed, so there are no current usage metrics for it.
- The screenshots use seeded demo data. Names, emails, idea content and points are fictional.

## Source and contact

The source is public at [github.com/mwasobaddy/KeNHAVATE-Remastered](https://github.com/mwasobaddy/KeNHAVATE-Remastered). Published with KeNHA's permission, confirmed by Eng. Victoria Okumu.

- Email: kelvinramsiel@gmail.com
- LinkedIn: [linkedin.com/in/kelvin-mwangi-wanjohi](https://www.linkedin.com/in/kelvin-mwangi-wanjohi)
