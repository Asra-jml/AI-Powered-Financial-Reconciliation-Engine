# Bahikhata — Settlement Integrity Engine

**Fintech engineering prototype · TypeScript · Express · SQLite · Vitest**

A read-only reconciliation prototype for comparing payment ledgers, gateway settlement records and bank credits. Designed to demonstrate precision-first transaction matching and auditable financial exceptions using synthetic data and test-mode integrations.

[Quick start](#quick-start) · [Architecture](#architecture) · [Testing](#testing-and-reproducibility) · [Limitations](#scope-and-limitations)

## The Settlement Identity

```
net_credited  ==  Σ captured_amount
                − Σ platform_fee
                − Σ gst_on_fee
                − Σ refunds
                − Σ adjustments (disputes, chargebacks, reversals)
                ± rounding_tolerance
```

## The Problem

> *"The 2026 builder consensus: verification capacity, not generation speed, is the bottleneck. Reconciliation, settlement and forecasting are still done by hand."*
> — Razorpay AI Buildathon Track 04 Brief

Indian merchants receive net settlement credits in bulk. Verifying that gross captures minus fees, GST, refunds and adjustments equals the bank credit is manual, so under-crediting and fee variance go undetected for months.

**Bahikhata** (the traditional Indian ledger) is a read-only settlement-integrity engine that reconciles a merchant's month three ways:

1. **Internal payment ledger** ↔ **Razorpay settlement/recon data** ↔ **Bank statement**
2. Recomputes fees and GST from a versioned schedule
3. Surfaces money the merchant was overcharged or never credited
4. Emits a typed, resolvable exception list

## Architecture

```
[Ledger CSV/JSON]   [Razorpay test-mode API]   [Bank statement file]
        │                    │ (read-only)             │
        ▼                    ▼                         ▼
                 ┌──────────────────────────┐
                 │  Ingest + Normalise      │  content-hash → idempotent
                 │  (zod validated)         │  amounts → integer paise
                 └────────────┬─────────────┘
                              │
                  ┌───────────▼────────────┐
                  │ Narration Parser        │ ── LLM (typed out) ──┐
                  │ regex-first, LLM-fallback│                     │ measured
                  └───────────┬─────────────┘ ◀── regex baseline ──┘ marginal value
                              ▼
        ┌─────────────────────────────────────────────┐
        │ DETERMINISTIC MATCHER (pure, unit-tested)   │
        │  S1 exact identifier (UTR/RRN/settlement_id)│
        │  S2 batch identity check (the invariant)    │
        │  S3 bounded residual allocation (subset-sum)│
        │  precision-first: ambiguity → exception     │
        └─────────────────────┬───────────────────────┘
                              ▼
        ┌─────────────────────────────────────────────┐
        │ ARITHMETIC VERIFIER                          │
        │  fee_schedules (versioned, cited) → expected │
        │  GST recompute → variance detection          │
        └─────────────────────┬───────────────────────┘
                              ▼
     [Exception Classifier (closed taxonomy)]
                              ▼
     [Append-only audit_log] → [Metrics Harness] → [Dashboard]
```

### Trust Boundary

**The core demo matcher is deterministic:** regex-first narration parsing with an optional schema-validated LLM fallback feeds matching and verification logic. The separate live-reconciliation prototype route uses Gemini to parse uploaded CSV records, including amounts, and persists the parsed records; it is not yet suitable for real bank statements. See the limitations below.

## Illustrative evaluation targets

These are approximate figures reported in the original project documentation for simulated data, not independently verified production benchmarks. Run the seeded demo to obtain actual results for your environment.

| Method | Match (Count) | Match (Value) | False Match |
|--------|--------------|---------------|-------------|
| **Bahikhata** | ~85-92% | ~88-95% | **0.00%** |
| Naive (amount+date) | ~60-70% | ~65-75% | ~2-5% |
| Oracle (ground truth) | ~97% | ~98% | 0.00% |


## Exception Taxonomy

| Class | Severity | Detectable As |
|-------|----------|---------------|
| `MISSING_CREDIT` | Critical | Settlement reported, no bank credit |
| `FEE_VARIANCE` | High | Fee charged ≠ schedule |
| `GST_VARIANCE` | High | GST recomputation mismatch |
| `DUPLICATE_CREDIT` | Critical | Duplicate bank credit |
| `TIMING_BREAK` | Medium | Credit outside expected window |
| `UNSETTLED_CAPTURE` | High | Capture never settled, aged >7d |
| `NARRATION_UNPARSEABLE` | Low | Bank narration can't be parsed |
| `AMBIGUOUS_MATCH` | Medium | Two subsets sum identically |
| `SETTLEMENT_IDENTITY_BREAK` | Critical | Settlement equation doesn't hold |
| `UNMATCHED_BANK_CREDIT` | High | Bank credit with no settlement |
| `UNMATCHED_PAYMENT` | Medium | Payment with no settlement |
| `ROUNDING_VARIANCE` | Info | Small rounding difference |

## Quick Start

```bash
# Clone and install
git clone https://github.com/Asra-jml/AI-Powered-Financial-Reconciliation-Engine.git
cd AI-Powered-Financial-Reconciliation-Engine
npm ci

# Run demo (500 records, seed 42)
npm run demo -- --seed 42 --records 500

# Start API + Dashboard
npm run dev
# Open http://localhost:3000

# Generate data only
npm run generate -- --seed 42 --records 5000
```

### Docker

```bash
docker-compose up
# Open http://localhost:3000
```

## What is Real vs Simulated

| Component | Status |
|-----------|--------|
| Engine, matcher, verifier, schema |  REAL |
| Fee/GST recomputation from versioned schedule |  REAL |
| Exception classification & evidence chains |  REAL |
| Deterministic matching and idempotency mechanisms | IMPLEMENTED (demo scope) |
| Razorpay API reads (test-mode) |  TEST-MODE |
| Merchant-month data volume |  SIMULATED |
| Bank statement & narrations |  SIMULATED |
| Injected breaks (fee variance, missing credits) |  SIMULATED |

## Stack

- **Node.js + TypeScript + Express** — compile-time safe exception taxonomy
- **SQLite** (better-sqlite3) — zero-config, WAL mode, trigger-enforced constraints
- **Zod** — runtime validation on all boundaries
- **Claude / Gemini APIs** (optional) — narration parsing and prototype CSV extraction
- **No LangGraph, no multi-agent, no vector DB, no Redis**

## Testing and reproducibility

```bash
npm ci
npm run build
npm test
npm run demo -- --seed 42 --records 500
```

The repository contains tests for identifier matching, settlement identity, residual matching, fee verification, exception classification, ingestion, narration parsing, integration and graceful degradation. See [`tests/`](tests/) and [`scripts/pre-submit.sh`](scripts/pre-submit.sh).

## Scope and limitations

- This is a hackathon prototype, not a production banking service. It does not initiate payments or move funds.
- Use synthetic data and your own test-mode credentials only. Keep secrets in a local `.env` file.
- The demo API authentication is intentionally permissive; do not deploy it publicly or expose the database.
- The optional live CSV ingestion path needs stronger schema validation, exact amount verification and privacy controls before production use. Never upload real customer statements to the demo.
- Approximate evaluation figures should be replaced with measured results from reproducible runs before presenting them as benchmark claims.

**Track 04 — AI Finance Controller** | Razorpay AI Buildathon 2026
