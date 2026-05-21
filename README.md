# IAVROK Platform

The IAVROK Platform is a multi-domain SaaS API infrastructure serving fintech, healthcare, e-commerce, and enterprise customers globally.

## Architecture

- `auth/` — Authentication, JWT, session management, rate limiting
- `payments/` — Payment processing, webhooks, idempotency
- `records/` — Audit trail, encryption, compliance logging  
- `inventory/` — Stock management, transactions
- `notifications/` — Multi-channel: email, SMS, push
- `analytics/` — Event tracking, aggregation, reporting
- `media/` — Upload, processing, CDN delivery
- `billing/` — Subscriptions, usage metering, proration

## Stack

- Python 3.11 (FastAPI)
- TypeScript (API clients)
- Java (payments service — legacy)
- Go (notifications microservice)
- PostgreSQL
- Redis

## Team

Built by the IAVROK engineering team since 2022.
