# Cadebeck HRM

HR, attendance, leave and payroll software for small and mid-sized organisations. The public site and the staff application run from one Laravel codebase.

**Live:** [cadebeckhr.com](https://www.cadebeckhr.com)
**Source:** [github.com/mwasobaddy/CADEBECK](https://github.com/mwasobaddy/CADEBECK)
**Role:** full-stack developer. Delivered the platform and continues to maintain it.
**Stack:** Laravel 12, PHP 8.2, Livewire 3 with Volt and Flux, Tailwind CSS 4, MySQL, Pest.

## The problem

Small and mid-sized organisations often run HR on spreadsheets and WhatsApp: employee records in one file, leave in another, payroll in a third. The work is repetitive, the history is hard to audit, and a payroll mistake is expensive.

Cadebeck puts the employee record, the organisation structure, attendance, leave and payroll in one tenant-scoped system.

## What I built

- **Employee records.** Branches, departments, designations, locations, contract types and employee documents.
- **Attendance.** Clock in and clock out, plus an attendance management view for administrators.
- **Leave.** Staff apply for leave, managers approve it, and administrators see all leave or only their own.
- **Payroll.** Monthly runs with basic pay, allowances, overtime, bonuses, loans and repayments. PAYE, NHIF and NSSF deductions are calculated per run. Payslips are generated as PDFs and kept in each employee's history.
- **Recruitment.** Job adverts, a public careers page, applications, vetting and CV download.
- **Wellbeing.** Staff check-in responses and reports for administrators.
- **Access control.** Roles and permissions, a platform staff area for provisioning client organisations, and an audit trail.
- **Localisation.** Language switching and translated interface strings.

## Screenshots

![Cadebeck public home page](../assets/cadebeck/home.png)

*The public home page. The dashboard card is a product mock, not live customer data.*

![Cadebeck features page](../assets/cadebeck/features.png)

*The public feature page, which mirrors the modules in the application.*

![Employee list](../assets/cadebeck/employees.png)

*The employee list in the seeded demo client. Names, emails and phone numbers are synthetic.*

![Departments](../assets/cadebeck/departments.png)

*Branches and departments in the demo client.*

![Staff sign-in](../assets/cadebeck/login.png)

*Staff sign-in.*

## Architecture

```mermaid
flowchart LR
  Browser[Livewire 3 + Volt + Flux] --> Laravel[Laravel 12]
  Laravel --> DB[(MySQL or SQLite)]
  Laravel --> PDF[Dompdf payslips]
  Laravel --> Sheet[OpenSpout import and export]
  Laravel --> Mail[Mail notifications]
  Laravel --> Tenant[ClientContext + spatie multitenancy]
  Laravel --> Permissions[spatie permission]
```

- `spatie/laravel-multitenancy` in single-database mode. `Client` is the tenant model.
- `spatie/laravel-permission` for roles and per-module permissions.
- Dompdf for payslips and OpenSpout for spreadsheet import and export.
- Livewire 3 with Volt and Flux for the server-driven UI.
- Pest for the test suite.

## Decisions

### 1. Single-database multitenancy

Every client-owned table carries a `client_id`, and `ClientContext` resolves the current client for the request. Platform staff, such as Developers and System Admins, sit outside any client and use a separate area to provision and manage client organisations.

The test suite includes model isolation tests, client provisioning tests, permission visibility tests and system administrator tests. The trade-off is that every query must be scoped, so tenant isolation is covered by tests instead of assumed.

### 2. Server-driven UI with Livewire

The application is built with Livewire, Volt and Flux rather than a separate React SPA. Forms, tables, filters and approvals stay in PHP, with small islands of browser state where they are needed.

That keeps the admin workflows fast to build and the deployment simple: one Laravel application, one asset build, one place to reason about permissions. The trade-off is less client-side interactivity than a full SPA for highly dynamic screens.

### 3. Payroll is a workflow, not a spreadsheet

Payroll is modelled as a run with allowances, deductions, overtime, bonuses, loans and repayments. Statutory deductions are calculated per run, payslips are generated server-side as PDFs, and the history is kept per employee. CSV import and export cover the cases where payroll data starts or ends in a spreadsheet.

The trade-off is that statutory rates change. The rates need a review before each payroll cycle, and the calculations should be checked against the current Kenyan rules.

## Status and limits

- The platform is live at [cadebeckhr.com](https://www.cadebeckhr.com).
- The test suite has 24 feature test files covering tenant isolation, client provisioning, permissions, payroll notifications and wellbeing response scoping.
- There is no public demo account. Access is provisioned per client organisation.
- Payroll rates need to be reviewed before each cycle.
- The marketing site and the application share one codebase, which keeps deployment simple but couples public and internal routes.
- The screenshots use the seeded demo client. The public home page uses a product mock, not live customer data.

## Source and contact

The source is public at [github.com/mwasobaddy/CADEBECK](https://github.com/mwasobaddy/CADEBECK). Published with the client's permission.

- Email: kelvinramsiel@gmail.com
- LinkedIn: [linkedin.com/in/kelvin-mwangi-wanjohi](https://www.linkedin.com/in/kelvin-mwangi-wanjohi)
