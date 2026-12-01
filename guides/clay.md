# Use MyTollBooth in Clay

**5-minute setup. No API key. No signup. Pay per row in USDC.**

## What you get

| Column | What it tells you | Cost |
|--------|-------------------|------|
| Trust Level | low / verified / unknown | $0.02/row |
| Tx Count | Total on-chain transactions | $0.02/row |
| Wallet Active | true / false | $0.02/row |
| Trust Score | 0-100 (agent identity) | $0.02/row |
| Wallet Age | Days since first tx | $0.02/row |
| USDC Balance | Current balance on Base | $0.02/row |

## Setup (3 steps)

### 1. Add HTTP API enrichment

In your Clay table:
- Click **Add enrichment**
- Search for **"HTTP API"**
- Select it, go to **Configure** tab

### 2. Configure the request

**For wallet trust score:**

| Field | Value |
|-------|-------|
| Method | GET |
| URL | https://risk-api-production-af85.up.railway.app/trust?wallet=/Wallet Address |
| Auth | None |

**For full agent identity (trust score + age + balance):**

| Field | Value |
|-------|-------|
| Method | GET |
| URL | https://risk-api-production-af85.up.railway.app/verify-agent?wallet=/Wallet Address |
| Auth | None |

> Replace `/Wallet Address` with the column that contains your lead's wallet address.

### 3. Map response fields

**From /trust:**
- risk_level → "Trust Level"
- total_transactions → "Tx Count"
- active → "Wallet Active"

**From /verify-agent:**
- trust_score → "Trust Score"
- classification → "Classification" (established / active / new / unverified)
- age_days → "Wallet Age"
- usdc_balance → "USDC Balance"
- safe → "Safe to Transact"

## Payment

- Protocol: x402 (automatic)
- Asset: USDC on Base
- First call free each hour per wallet
- No API key, no signup, no monthly fee

## Other endpoints for Clay workflows

| Use case | Endpoint | Cost |
|----------|----------|------|
| Domain due diligence | GET https://risk-api-production-af85.up.railway.app/due-diligence?domain=/Domain | $0.05 |
| URL safety check | POST https://url-intel-api-production.up.railway.app/find | $0.01 |
| Transaction risk score | POST https://risk-api-production-af85.up.railway.app/score-tx | $0.05 |
| Payment verification | POST https://risk-api-production-af85.up.railway.app/verify | $0.02 |

## Full API docs

- OpenAPI: https://risk-api-production-af85.up.railway.app/openapi.json
- x402 manifest: https://risk-api-production-af85.up.railway.app/.well-known/x402
- MCP (40 tools): https://x402-api-production-bd43.up.railway.app/mcp

## Questions

- Email: support@mytollbooth.com
