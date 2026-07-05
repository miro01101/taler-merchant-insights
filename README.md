# Taler Merchant Insights

Open-source analytics, accounting export and reconciliation toolkit for merchants using GNU Taler.

## Status

This repository is currently in the proposal and early design stage.

The project is being prepared for the NGI TALER open call. The goal is to build a reusable free/open-source toolkit that helps merchants, accountants and FOSS integrators understand and verify GNU Taler merchant payment operations.

This is not an official GNU Taler project. It is intended to complement the GNU Taler Merchant Backend and the wider Taler ecosystem.

## Project summary

Taler Merchant Insights will run next to an existing GNU Taler Merchant Backend.

It will ingest merchant-side operational data such as:

- orders;
- payment status;
- refunds;
- webhook events;
- settlement-related information;
- optional imported bank settlement data.

The toolkit will normalise this information into a documented analytical data model and provide:

- revenue dashboards;
- paid / unpaid / refunded / settled order reports;
- refund reports;
- fee and amount reports;
- reconciliation views;
- discrepancy detection;
- accounting-friendly CSV/JSON exports;
- audit trail;
- Docker demo environment;
- synthetic test dataset;
- developer and user documentation.

## Why this project exists

GNU Taler provides privacy-preserving digital payments and a Merchant Backend for payment operations.

However, merchants and integrators also need practical business-facing tooling around payment operations:

- What was paid?
- What was refunded?
- What has been settled?
- Which orders are still unpaid?
- Are there mismatches between orders, payments, refunds and settlement records?
- Can this data be exported for accounting or audit workflows?
- Can future ERP/e-commerce integrations reuse a common reporting and reconciliation layer?

This project focuses on that horizontal merchant analytics and accounting layer.

## Scope

The project will build:

1. Merchant Backend data ingestion
2. Webhook/event ingestion
3. Normalised analytical data model
4. Reconciliation state model
5. Rule-based discrepancy checks
6. Merchant-facing dashboard/API
7. CSV/JSON accounting exports
8. Append-only audit trail
9. Synthetic test data
10. Docker-based demo setup
11. Documentation for users and developers

## Non-goals

This project will not:

- replace the GNU Taler Merchant Backend;
- replace existing Taler payment, refund or settlement logic;
- implement a new payment protocol;
- become a proprietary SaaS product;
- build an ERP-specific connector for only one system;
- use black-box AI for financial reconciliation.

The goal is to make existing Taler merchant operational data more understandable, auditable and reusable.

## Planned architecture

```text
GNU Taler Merchant Backend
        |
        | REST API / webhooks
        v
Ingestion service
        |
        v
Analytical data model
        |
        +--> Reconciliation engine
        +--> Discrepancy rules
        +--> Audit trail
        |
        v
Dashboard/API + CSV/JSON exports
