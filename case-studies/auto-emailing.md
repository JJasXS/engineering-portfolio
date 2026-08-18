# Scheduled email worker

.NET Windows Service that sends clock-based SQL Accounting emails: outstanding reports and sales-order transfer attachments (Excel + PDF).

## Problem

Finance and operations needed unattended daily/weekly sends from live Firebird data, using SMTP already stored on `SY_USER`, with an append-only send history.

## Architecture

```mermaid
flowchart TD
    Svc[Windows Service] --> Sched[Schedule]
    Sched --> Fb[(Firebird)]
    Svc --> XL[ClosedXML]
    Svc --> PDF[QuestPDF]
    Svc --> Mail[MailKit]
    Svc --> Log[Send history files]
```

## Decisions

- **Worker + Windows Service** instead of a web app, because there is no interactive UI for the daily batch.
- **SMTP from `SY_USER` UDF fields** so mail config stays with the ERP user row.
- **Optional share-folder export** for SO transfer files next to SQL Accounting.

## Stack

C# / .NET 10 Worker, Firebird, MailKit, ClosedXML, QuestPDF, AWS Secrets Manager.

Source is private. Walkthrough available on request.
