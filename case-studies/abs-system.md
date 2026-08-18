# Appointment booking

ASP.NET Core MVC calendar for staff: book services against SQL Accounting customers, complete visits with e-sign, print day sheets.

## Problem

Office and branch staff needed a monthly calendar, day view, multi-service bookings, cancel-without-delete, and a customer signature step, while customers remain in Firebird.

## Architecture

```mermaid
flowchart TD
    Browser[Browser MVC] --> Ctl[Calendar Appointment Customer]
    Ctl --> Fb[(Firebird)]
    Ctl --> Sql[(Optional LocalDB)]
    Ctl --> Pdf[QuestPDF]
    Ctl --> Smtp[OTP mail]
```

## Decisions

- **Cancel keeps the row** so history is not destroyed.
- **QuestPDF** for day-sheet print rather than browser-only print CSS.
- **Tenant bootstrap** for Firebird host/path, same pattern as the other operations apps.

## Stack

C# / ASP.NET Core, MVC, Firebird, EF Core SQL Server (optional LocalDB), MailKit, QuestPDF, ImageSharp.

Source is private. Walkthrough available on request.
