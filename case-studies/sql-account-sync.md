# SQL Account Sync

Control plane for Master and Sub SQL Accounting databases. GitHub repository name: `multiDBSync`.

## Problem

Multiple company Firebird files need coordinated mappings and jobs. Blind copies or raw INSERT into company databases are unsafe. Reads must stay SELECT-only; writes must go through the official SQL Accounting REST API.

## Architecture

```mermaid
flowchart TD
    UI[Razor Pages] --> Orch[Jobs and mappings]
    Orch --> Central[(Central SYNC_ Firebird)]
    Orch --> RO[Read-only SELECT]
    RO --> Co[(Company FDB)]
    Orch --> API[SQL Accounting REST API]
    API --> Co
```

Roles: ADMIN, MANAGER, OPERATOR, VIEWER. Passwords use secret references (`env:` or Secrets Manager), not plaintext in config.

## Decisions

- **Not a clone of SQL Accounting.** Central DB holds `SYNC_*` control tables only.
- **`SqlGuard`** allows SELECT/WITH only against company files.
- **Dry-run** has no write adapter path.
- **Production API writes stay gated** until backup/recovery is documented and enabled.

## Stack

C# / ASP.NET Core 8, Firebird, MailKit, AWS Secrets Manager, xUnit tests with fakes.

Source is private. Walkthrough available on request.
