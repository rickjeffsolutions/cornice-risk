# CorniceRisk AI — Carrier API Integration Guide

**v2.3.1** (updated 2026-06-18, probably — check with Rémi if anything looks stale)

---

## Overview

This document covers how to integrate your carrier system with the CorniceRisk underwriting API. If you're reading this because something broke at 3am, skip to [Webhook Troubleshooting](#webhook-troubleshooting). If you're here for onboarding, read the whole thing, it's not that long.

> **NOTE:** This doc covers v2 of the API. v1 endpoints still work but we're deprecating them Q3 2026 per CR-2291. Yusuf is handling the migration guide for existing carriers.

---

## Authentication

### API Keys

All requests require a bearer token in the `Authorization` header. Keys are provisioned through the carrier portal. There are two key types:

| Key Type | Prefix | Use |
|----------|--------|-----|
| Live | `cnc_live_` | Production underwriting |
| Test | `cnc_test_` | Sandbox, rate-limited to 50 req/min |

```
Authorization: Bearer cnc_live_4xK9mP2qR5tBn7vL0dF3hA8cE1gI6w
```

**Do not** hardcode live keys in your integration code. I know this is obvious but I've seen the Pinnacle Re codebase so I'm saying it anyway.

### IP Allowlisting

We strongly recommend allowlisting your outbound IPs in the portal (Settings → Security → IP Rules). Not required, but our fraud team will throttle requests that come from rotating IPs after JIRA-8827 last February. Ask Dmitri if you need an exemption for your CI pipeline.

### Token Rotation

Keys do not expire automatically but you should rotate them every 90 days. The API will return a `X-Key-Expires-At` header on every response so you can track this. If a key is compromised, revoke it in the portal immediately — support can backfill the last 24h of requests for audit purposes.

---

## Base URLs

```
Production:  https://api.cornicerisk.com/v2
Sandbox:     https://sandbox.cornicerisk.com/v2
```

Both environments use identical request/response schemas. The sandbox returns synthetic snow data only — do not test against real exposure locations in sandbox, the terrain model is mocked and will give you nonsense results for anything above 2400m.

---

## Policy Pricing Request

### Endpoint

```
POST /v2/quote/avalanche
```

### Request Format

```json
{
  "carrier_ref": "string",
  "policy_type": "commercial_ski_ops | backcountry_guide | heli_ski | resort_liability",
  "effective_date": "YYYY-MM-DD",
  "expiry_date": "YYYY-MM-DD",
  "insured": {
    "name": "string",
    "jurisdiction": "ISO 3166-1 alpha-2",
    "naics_code": "string"
  },
  "exposure": {
    "locations": [
      {
        "label": "string",
        "lat": 46.8182,
        "lon": 8.2275,
        "elevation_m": 2100,
        "aspect": "N | NE | E | SE | S | SW | W | NW",
        "slope_degrees": 38,
        "terrain_features": ["convex_rollover", "lee_slope", "cliff_band"]
      }
    ],
    "visitor_days_annual": 40000,
    "guided_groups": true,
    "avalanche_control_program": true,
    "control_method": "explosive | gas | patrol_ski_cutting | none"
  },
  "limits": {
    "per_occurrence": 5000000,
    "aggregate": 10000000,
    "defense_costs": "within_limits | in_addition"
  },
  "deductible": 25000,
  "prior_losses": [
    {
      "date": "YYYY-MM-DD",
      "description": "string",
      "paid_amount": 0,
      "open": false
    }
  ]
}
```

### Required Fields

`carrier_ref`, `policy_type`, `effective_date`, `expiry_date`, `insured.name`, `insured.jurisdiction`, `exposure.locations` (min 1), `limits.per_occurrence`, `limits.aggregate`

Everything else is optional but significantly affects pricing confidence. If `avalanche_control_program` is omitted we assume `false` and rate accordingly — this is the biggest pricing lever we have so don't skip it.

### slope_degrees note

We validate this client-side and server-side. If you send values below 25° or above 65° the API won't error but our terrain model will flag the location as `low_confidence` and add a 15% uncertainty load. Most avalanche terrain is 30–45°. I spent two weeks calibrating this against the WSL Institute data so trust the warning.

<!-- TODO: add polygon support for exposure.locations — Rémi has been asking since March 14 and it's legitimately needed for heli ops with big tenure areas -->

### Response Format

```json
{
  "quote_id": "qte_01J2K...",
  "status": "indicative | referral | declined",
  "premium": {
    "annual": 42500,
    "currency": "USD",
    "rate_per_visitor_day": 1.0625
  },
  "confidence": "high | medium | low",
  "flags": [],
  "terrain_summary": {
    "locations_assessed": 3,
    "high_hazard_locations": 1,
    "dominant_aspect": "NE",
    "elevation_range_m": [1800, 2650]
  },
  "referral_reasons": [],
  "expires_at": "2026-06-26T23:59:59Z",
  "quote_pdf_url": "https://api.cornicerisk.com/v2/quote/qte_01J2K.../pdf"
}
```

Status `referral` means underwriting needs to look at it manually. SLA is 4 business hours for standard accounts, 1 hour for carriers on the Priority tier (vérifiez avec votre account manager si vous avez ce niveau). Declined means we won't write it — use the `referral_reasons` array to understand why and potentially restructure.

---

## Webhook Setup

### Registration

```
POST /v2/webhooks
```

```json
{
  "url": "https://your-system.example.com/hooks/cornicerisk",
  "events": ["quote.bound", "policy.issued", "claim.opened", "claim.updated", "referral.decision"],
  "secret": "your_signing_secret_here"
}
```

Keep the `secret` safe. We use it to sign payloads (HMAC-SHA256) and you should verify signatures on every incoming request. See below.

### Signature Verification

Each webhook request includes a `X-Cornice-Signature` header:

```
X-Cornice-Signature: sha256=abc123...
```

Verify it like this (Python example, but the logic is the same everywhere):

```python
import hmac
import hashlib

def verify_webhook(payload_bytes, signature_header, secret):
    expected = "sha256=" + hmac.new(
        secret.encode(),
        payload_bytes,
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, signature_header)
```

If verification fails, return 403 and do not process the event. We retry failed webhooks (non-2xx response) with exponential backoff: 30s, 5m, 30m, 2h, 24h. After 5 failures the webhook is disabled and you'll get an email.

### Event Payloads

#### quote.bound

```json
{
  "event": "quote.bound",
  "timestamp": "2026-06-26T02:14:33Z",
  "data": {
    "quote_id": "qte_01J2K...",
    "carrier_ref": "your_ref_here",
    "bound_premium": 42500,
    "effective_date": "2026-07-01"
  }
}
```

#### claim.opened

```json
{
  "event": "claim.opened",
  "timestamp": "2026-06-26T02:14:33Z",
  "data": {
    "claim_id": "clm_09X4...",
    "policy_id": "pol_77B2...",
    "carrier_ref": "your_ref_here",
    "date_of_loss": "2026-06-25",
    "claimant_count": 2,
    "initial_reserve": 350000,
    "location": {
      "lat": 46.8182,
      "lon": 8.2275,
      "label": "Upper Trift bowl"
    }
  }
}
```

---

## Webhook Troubleshooting

This section exists because of what happened with Helvetia Re in November. You're welcome.

**Webhook fires but your system gets 200 yet nothing happens:** Check that you're reading the raw request body before any JSON parsing — some frameworks deserialize and re-serialize the body and the HMAC won't match anymore. Read bytes, verify, then parse.

**Getting 429 on quote requests:** Sandbox limit is 50/min, prod limit is 200/min per key. If you need more on prod, open a ticket — we can raise it for carriers with high-volume renewal cycles. Don't just add retry loops without backoff, por favor.

**Referral sitting for more than 4 hours:** Ping us directly. The referral queue has a known issue where policies with >5 locations sometimes get stuck in terrain validation. It's on the board as #441, Benedikt is on it but no ETA yet.

**Quote confidence is always "low":** Almost always missing elevation data or slope_degrees. Also happens if your coordinates land in the ocean — double-check your lat/lon aren't swapped. We've seen this. More than once.

---

## Rate Limits & Error Codes

| HTTP Status | Meaning |
|-------------|---------|
| 200 | OK |
| 202 | Accepted (async, check quote_id) |
| 400 | Bad request — check `errors` array in response body |
| 401 | Invalid or missing API key |
| 403 | IP not allowlisted, or signature mismatch on webhook |
| 422 | Validation error — field-level details in response |
| 429 | Rate limited |
| 503 | We're down, check status.cornicerisk.com |

Error response body:

```json
{
  "error": "validation_error",
  "message": "slope_degrees must be a number",
  "errors": [
    {
      "field": "exposure.locations[0].slope_degrees",
      "code": "invalid_type",
      "message": "Expected number, got string"
    }
  ],
  "request_id": "req_a1b2c3..."
}
```

Always log `request_id`. When you contact support this is the first thing they'll ask for.

---

## Sandbox Test Scenarios

Use these `carrier_ref` values in the sandbox to trigger specific responses:

| carrier_ref prefix | Behavior |
|--------------------|---------|
| `TEST_HIGH_HAZARD_` | Returns high-hazard terrain flags |
| `TEST_REFERRAL_` | Always returns status: referral |
| `TEST_DECLINE_` | Always returns status: declined |
| `TEST_CLAIM_` | Triggers synthetic claim.opened webhook 60s after bind |
| `TEST_LATENCY_` | Adds 8–12s delay (for timeout testing) |

---

## Changelog

**v2.3.1** (2026-06-18) — Added `defense_costs` field to limits object. Fixed bug where `heli_ski` policy type wasn't pricing correctly for southern-aspect terrain. Rémi finally.

**v2.3.0** (2026-05-02) — `terrain_features` array added to location object. Breakout of `control_method` from boolean into enum.

**v2.2.x** (2026-02) — Deprecated `/v1/quote` endpoint (still works, don't rely on it).

**v2.1.0** (2025-11) — Webhook signature scheme changed from MD5 to HMAC-SHA256. If you're still on MD5 verification something is very wrong.

---

*Questions? carriers@cornicerisk.com or ping #carrier-integrations in the partner Slack. Yusuf handles most carrier onboarding, Rémi owns the terrain model questions.*