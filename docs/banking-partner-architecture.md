# NORTHMERE — Banking-partner architecture plan

**Status: planning only. No live financial functionality is implemented.**

NORTHMERE is currently a fictional, browser-only demonstration hosted on GitHub Pages. This document describes a safe future architecture for a possible UK fintech service using an appropriately authorised banking or e-money partner. It is not evidence of regulatory approval, a partner relationship, or permission to provide financial services.

## Non-negotiable boundary

Until the business has appropriate legal advice, regulatory permissions or a documented authorised-partner arrangement, and completed security/compliance reviews:

- Do not accept deposits, hold customer funds, initiate or receive payments, issue cards, or connect to real bank accounts.
- Do not collect identity documents, bank credentials, payment-card details, account numbers, or other sensitive financial/customer data.
- Do not display simulated balances or sample transactions as real.
- Keep all existing dashboard actions clearly labelled as fictional demonstrations.
- Never put provider secrets, API keys, access tokens, or private credentials in this static website or its GitHub Pages bundle.

## Proposed high-level architecture

The current static site should remain a presentation layer only. A future production service would need a separately hosted, secured backend; GitHub Pages cannot run the server-side components below.

```text
Web / mobile app
      |
      | HTTPS, authenticated session
      v
NORTHMERE backend API
      |
      +-- Identity and access service
      +-- Customer and consent records
      +-- Product / account orchestration
      +-- Payment instruction workflow
      +-- Ledger and reconciliation
      +-- Risk, fraud and compliance controls
      +-- Audit trail and monitoring
      |
      v
Partner adapter (server-side only)
      |
      v
Authorised banking / e-money partner
      |
      +-- Account and safeguarding arrangements
      +-- Payment rails and settlement
      +-- Card issuing (if contractually supported)
      +-- Partner compliance and operational controls
```

The exact responsibilities must be agreed in writing with the selected partner. Do not assume that a partner's permissions automatically cover every NORTHMERE activity.

## Suggested backend boundaries

| Component | Responsibility |
|---|---|
| Identity | Secure sign-in, session management, account recovery and access controls |
| Customer records | Minimum necessary customer profile and consent records |
| Partner adapter | A server-side integration boundary that translates NORTHMERE requests into the selected partner's documented API |
| Account service | Read partner-confirmed account/product information; never invent balances |
| Payments service | Validate and track permitted payment requests with idempotency and explicit status handling |
| Ledger | Immutable, double-entry internal records where required, reconciled against partner statements |
| Webhooks | Verify signatures, reject replays, process events idempotently |
| Audit and monitoring | Tamper-evident event history, alerts, operational metrics and incident records |

## Provider-neutral adapter contract (design only)

A future backend may define an interface similar to the following. This is a design sketch, not a working banking integration. Implement it only against a partner's approved sandbox and documentation after authorisation and contract review.

```ts
type PartnerResult<T> =
  | { status: "confirmed"; data: T; partnerReference: string }
  | { status: "pending"; partnerReference: string }
  | { status: "rejected"; reasonCode: string };

interface BankingPartnerAdapter {
  getCapabilities(): Promise<{
    accounts: boolean;
    payments: boolean;
    cards: boolean;
    webhooks: boolean;
  }>;

  // Read-only, partner-confirmed data.
  getAccount(accountRef: string): Promise<PartnerResult<{
    currency: string;
    availableBalanceMinor: number;
    asOf: string;
  }>>;

  // Payment methods must remain unavailable until explicitly approved
  // by the partner, legal/compliance reviewers and production controls.
}
```

Never treat a request accepted by NORTHMERE as proof that a payment has settled. Keep pending, confirmed, rejected, reversed and failed states distinct.

## Data and security principles

- Use least-privilege access and strong staff authentication.
- Encrypt data in transit and at rest; manage secrets in a dedicated server-side secret store.
- Keep provider credentials exclusively on the backend.
- Minimise retained personal data and define deletion/retention schedules with qualified privacy advice.
- Verify webhook signatures, timestamps and replay protection.
- Use idempotency keys for retryable operations.
- Reconcile partner records and the internal ledger; alert on mismatches.
- Maintain tested backups, incident response, access logs and security reviews.
- Do not store card security codes or raw banking passwords.
- Complete independent security testing before any live pilot.

## UK readiness gates

Before any real customer or money movement:

1. Obtain qualified UK legal and regulatory advice on the exact business model and activities.
2. Confirm the required FCA/PRA permissions, exemptions (if any), and which regulated entity performs each activity. Do not describe NORTHMERE as a bank unless it is legally entitled to do so.
3. Complete partner due diligence and sign contracts defining responsibilities, safeguarding, complaints, customer communications, data processing, service levels, audit rights and exit arrangements.
4. Agree customer eligibility, identity verification, financial-crime controls, fraud monitoring and complaints handling with qualified compliance professionals.
5. Complete privacy impact, data-protection, security, operational-resilience and outsourcing reviews.
6. Test only in an approved sandbox with synthetic data; obtain written sign-off before any production connection.
7. Launch only after all required approvals, controls, partner permissions and operational support are in place.

## Suggested delivery phases

- **Phase 0 — Current demo:** Keep GitHub Pages static and fictional. No real customer data or money.
- **Phase 1 — Product design:** Document customer journeys, intended products, responsibilities, data flows and partner requirements.
- **Phase 2 — Technical prototype:** Build a separate backend using mock adapters and synthetic data only. Do not connect a real provider.
- **Phase 3 — Partner sandbox:** Only after the appropriate business, adult governance, legal/compliance and partner onboarding steps, integrate against a partner-approved sandbox.
- **Phase 4 — Controlled readiness:** Independent security testing, reconciliation tests, operational procedures, customer support and written approvals.
- **Phase 5 — Production consideration:** A live launch is a separate decision and must not happen automatically from a code deployment.

## Immediate next technical task

Keep this repository as the public static demo and planning documentation. If a backend prototype is later created, place it in a separate private development environment with mock data and no production credentials. Do not add real banking endpoints to GitHub Pages.
