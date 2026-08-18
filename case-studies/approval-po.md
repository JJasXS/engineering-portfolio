# Purchase order approval

ASP.NET Core 8 Razor Pages application for reviewing purchase and sales orders, scanning POs into goods received, and running maintenance barcode scans against a SQL Accounting (Firebird) company file.

## Problem

SQL Accounting already stores purchase orders, sales orders, and stock. Approvers and warehouse staff still needed a browser workflow: OTP sign-in, role-gated modules, approve/reject with bulk actions, and a camera scan path that can optionally use OpenAI vision on document photos.

## Architecture

```mermaid
flowchart TD
    Browser[Browser Razor Pages] --> Auth[Email OTP and roles]
    Auth --> Modules[PO SO Scan Received Maintenance]
    Modules --> Fb[(Firebird company file)]
    Modules --> Tenant[Tenant config HTTP API]
    Tenant --> SM[AWS Secrets Manager]
    Modules --> OCR[OpenAI vision OCR optional]
```

Company books stay in Firebird. Connection host/path load at runtime from a tenant-config API. SMTP and OpenAI keys resolve from Secrets Manager when the tenant record includes a secret reference.

## Decisions

- **Razor Pages over a separate SPA** so operators get a single deployable Windows Service with server-rendered forms.
- **OTP against `SY_USER`** rather than a new user database, so access tracks the ERP user list.
- **OCR is optional and server-side** (`OPENAI_API_KEY` never goes to the browser).
- **TLS PFX is operator-supplied**, not committed.

## Stack

C# / ASP.NET Core 8, Firebird, MailKit, AWS Secrets Manager, OpenAI HTTP API, optional Web Push.

Source is private. Walkthrough available on request.
