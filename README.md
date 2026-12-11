# Shopisync — Architecture Overview

> Documentation only. This repository contains **no source code, configuration, credentials or business data**.

## Purpose
Shopisync connects an **e-commerce platform** to an **ERP**:

- Receives order, product and customer events from the storefront through webhooks.
- Maps and forwards them to the ERP (invoicing, stock, customer records).
- Keeps stock levels and order statuses consistent in both directions.
- Offers an admin back-office to inspect sync status and handle failures.

## Architecture

```mermaid
flowchart LR
    SHOP[E-commerce platform] -- signed webhooks --> API[Webhook endpoint]
    API --> MQ[[Message queue]]
    MQ --> WORKER[Queue consumer]
    WORKER --> ERP[(ERP API)]
    WORKER --> DB[(Relational DB)]
    WORKER -- Admin API --> SHOP
    ADMIN[Admin back-office] --> DB
    WORKER --> MON[Error monitoring]
```

| Layer | Role |
|---|---|
| Webhook endpoint | Validates the sender's signature and enqueues the event quickly |
| Message queue | Absorbs traffic bursts and enables safe retries |
| Consumers | Transform and push data to the ERP, respecting API rate limits |
| Database | Stores mappings, sync state and an audit trail |
| Admin back-office | Authenticated UI for operators |
| Monitoring | Centralized error reporting |

## Languages & stack
- **PHP** — Symfony framework, Doctrine ORM
- **SQL** — MySQL
- **Messaging** — AMQP message broker (Symfony Messenger)
- **Twig** — back-office templates
- **Infrastructure** — Docker / Docker Compose, Nginx

## Security design
- Incoming webhooks are verified with a cryptographic signature before any processing.
- Secrets live in environment variables and a secret manager, never in the repository.
- Idempotent handlers make replayed events safe.
- Only the reverse proxy is public. Database and queue are reachable only on the internal network.
- Rate-limiting middleware protects third-party APIs, and errors are scrubbed of personal data before reporting.
- Least-privilege API credentials are used for each integration.
