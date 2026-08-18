# eQuotation

Python Flask portal plus FastAPI for quotations, RFQs, and supplier bidding on SQL Accounting data.

## Problem

Customers, staff, and suppliers needed a browser portal instead of desktop-only quotation entry. Quotations still have to land in the company Firebird file and, when configured, in the official SQL Accounting HTTP API (SigV4).

## Architecture

```mermaid
flowchart TD
    Browser[Browser] --> Flask[Flask UI]
    Flask --> FastAPI[FastAPI SQL layer]
    Flask --> Fb[(Firebird)]
    FastAPI --> SqlHttp[SQL Accounting HTTP API]
    Flask --> Tenant[Tenant bootstrap]
    Tenant --> SM[Secrets Manager]
    Flask --> OpenAI[OpenAI assistants]
```

`python main.py` serves Flask and mounts FastAPI under `/eq-sql-api`. Roles: Customer, Admin/staff, Supplier, plus guest sign-in.

## Decisions

- **Keep Flask for pages** (existing session and templates) and add FastAPI for a typed REST surface rather than rewriting the UI.
- **Tenant bootstrap over hardcoded DSNs** so one build can serve multiple company files.
- **Secrets Manager refs** for SQL API and OpenAI keys; local `.env` only for development.

## Stack

Python 3, Flask, FastAPI, Pydantic, Firebird (`fdb`), botocore, OpenAI SDK.

Source is private. Walkthrough available on request.
