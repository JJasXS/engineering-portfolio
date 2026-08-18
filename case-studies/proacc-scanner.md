# Warehouse barcode scanner

ASP.NET Core 8 PWA for phone cameras: scan a stock barcode, confirm or correct location and project, add remarks, write last-scan data back to Firebird.

## Problem

Warehouse staff needed a one-handed scan loop against live SQL Accounting items (`ST_ITEM` and related UDF columns) without opening the desktop client.

## Architecture

```mermaid
flowchart TD
    Phone[Phone PWA] --> Pages[Login Dashboard Scanner]
    Pages --> Fb[(Firebird)]
    Pages --> Tenant[Tenant config API]
    Pages --> Smtp[SMTP OTP]
```

Installable via `manifest.webmanifest` and a service worker.

## Decisions

- **PWA instead of a native app** so the same .NET site runs on Android and iOS browsers.
- **OTP email** aligned with the other operations tools.
- **Optional DDL** for UDF columns is off by default (`Scanner:AutoEnsureDatabaseObjects`).

## Stack

C# / ASP.NET Core 8, Firebird, MailKit, AWS Secrets Manager.

Source is private. Walkthrough available on request.
