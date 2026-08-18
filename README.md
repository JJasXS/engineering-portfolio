# Engineering portfolio

Case studies from production software I design and maintain: C# / .NET, Python, Firebird/SQL Accounting, AWS, and browser-based operations tools.

Enterprise source repositories are private (client and company systems). This repo describes architecture and engineering decisions without proprietary code, credentials, or internal hostnames.

## Case studies

| Project | Role in the stack | Languages |
|---------|-------------------|-----------|
| [Purchase order approval](case-studies/approval-po.md) | Flagship: approvals, scanning, OCR | C# / ASP.NET Core 8 |
| [eQuotation](case-studies/equotation.md) | Quotations, RFQ, supplier portal | Python / Flask / FastAPI |
| [Warehouse barcode scanner](case-studies/proacc-scanner.md) | Mobile PWA stock scans | C# / ASP.NET Core 8 |
| [SQL Account Sync](case-studies/sql-account-sync.md) | Master/sub orchestration | C# / ASP.NET Core 8 |
| [Appointment booking](case-studies/abs-system.md) | Calendar, e-sign, print | C# / ASP.NET Core |
| [Scheduled email worker](case-studies/auto-emailing.md) | Windows Service reports | C# / .NET Worker |

Personal public work: [FinNotify](https://github.com/JJasXS/FinNotify) (Kotlin + n8n bank-notification pipeline, after review), [portfolio site](https://github.com/JJasXS/portfolio).

## Stack I actually use

- C#, ASP.NET Core (Razor Pages and MVC), .NET Worker / Windows Services
- Python, Flask, FastAPI
- Firebird (SQL Accounting company files)
- AWS Secrets Manager, tenant-config HTTP APIs, optional Dynamo-backed tenant records
- MailKit / SMTP OTP, OpenAI where the product needs it
- Role-based access, cookie + OTP auth

I do not list technologies I have not implemented in these systems.

## Contact

[ADD INFORMATION]
