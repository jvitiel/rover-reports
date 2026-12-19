# Careers Pilot Sandbox Verification Report

**Date:** 2026-12-19 18:24 ET (23:24 UTC)
**Host:** https://careers-pilot.4lgshelterapp.duckdns.org
**Origin header on all requests:** `https://www.fourlegsgoodnynj.org`

---

## Check A — GET /api/public/jobs

**Result: PASS**

- **HTTP status:** 200
- **Cache-Control header:** `no-store` ✅
- **Content-Type:** `application/json; charset=utf-8`
- **Response is a JSON array:** Yes ✅

### Full raw JSON response

```json
[{"job_number":"2026-004","title":"TEST <b>Markup</b> & \"Quotes\" <img src=x onerror=alert(1)>","employment_type":"Per diem","pay_basis":"Hourly","pay_min":20,"pay_max":20,"location":"RG CARES Animal Shelter, Pomona, NY","summary":"If any of this title shows as bold, a picture or a pop-up, the page is inserting job text as HTML.","responsibilities":["Invented duty one","Invented duty two"],"requirements":["Invented requirement"],"reports_to":null,"schedule":null,"benefits":null,"posted_date":"2026-12-19","closing_date":"2026-12-19"},{"job_number":"2026-003","title":"TEST Shelter Manager","employment_type":"Full-time","pay_basis":"Salary","pay_min":52000,"pay_max":61500,"location":"RG CARES Animal Shelter, Pomona, NY","summary":"An invented job with every field filled in.","responsibilities":["Invented duty one","Invented duty two"],"requirements":["Invented requirement"],"reports_to":"TEST Director","schedule":"Monday to Friday","benefits":"Invented benefit one\nInvented benefit two","posted_date":"2026-12-19","closing_date":"2027-01-02"},{"job_number":"2026-002","title":"TEST Kennel Attendant","employment_type":"Part-time","pay_basis":"Hourly","pay_min":18,"pay_max":20.5,"location":"RG CARES Animal Shelter, Pomona, NY","summary":"An invented job for testing the website.","responsibilities":["Invented duty one","Invented duty two"],"requirements":["Invented requirement"],"reports_to":null,"schedule":"Weekends, 8 am to 2 pm","benefits":null,"posted_date":"2026-12-19","closing_date":null}]
```

### Field analysis (first job: 2026-004)

| Field | JSON type | Contract field? | Match? |
|-------|-----------|----------------|--------|
| job_number | string | ✅ | ✅ |
| title | string | ✅ | ✅ |
| employment_type | string | ✅ | ✅ |
| pay_basis | string | ✅ | ✅ |
| pay_min | number | ✅ | ✅ |
| pay_max | number | ✅ | ✅ |
| location | string | ✅ | ✅ |
| summary | string | ✅ | ✅ |
| responsibilities | array (of strings) | ✅ | ✅ |
| requirements | array (of strings) | ✅ | ✅ |
| reports_to | null | ✅ (nullable) | ✅ |
| schedule | null | ✅ (nullable) | ✅ |
| benefits | null | ✅ (nullable) | ✅ |
| posted_date | string | ✅ | ✅ |
| closing_date | string | ✅ (nullable) | ✅ |

- **Missing contract fields:** None
- **Extra fields:** None
- **Type mismatches:** None

### Nullable field check

Job 2026-004 has `reports_to: null`, `schedule: null`, `benefits: null`. Job 2026-002 has `closing_date: null`. All four nullable fields appear as JSON `null` in at least one job. ✅

### HTML-in-title XSS canary

**Present.** Job 2026-004 exact title string:

```
TEST <b>Markup</b> & "Quotes" <img src=x onerror=alert(1)>
```

Note: its `closing_date` is `"2026-12-19"` (today), so it may disappear from the listing after today.

### All job_number values returned

- 2026-004
- 2026-003
- 2026-002

(2026-001 is absent — consistent with it being a closed/expired job.)

---

## Check B — Baseline valid general application

**Result: PASS**

- **HTTP status:** 200
- **Response body:** `{"ok":true}`

All required field names and choice values accepted without error. ✅

---

## Check C — Missing required field (email omitted)

**Result: PASS**

- **HTTP status:** 400
- **Response body:**
```json
{"ok":false,"error":"invalid","message":"Please check the highlighted answers.","errors":{"email":"This is required."}}
```

- `errors.email` present ✅
- Error type is `"invalid"` ✅

---

## Check D — Closed job number (2026-001)

**Result: PASS**

- **HTTP status:** 400
- **Response body:**
```json
{"ok":false,"error":"invalid","message":"Please check the highlighted answers.","errors":{"job_number":"This job is no longer open. You can still send a general application."}}
```

- Exact `errors.job_number` value: `"This job is no longer open. You can still send a general application."` ✅

---

## Check E — Unknown form_version (999)

**Result: PASS**

- **HTTP status:** 400
- **Response body:**
```json
{"ok":false,"error":"invalid","message":"Please check the highlighted answers.","errors":{"form_version":"This page is out of date. Please refresh it and try again."}}
```

- `errors.form_version` present ✅
- Message: `"This page is out of date. Please refresh it and try again."` ✅

---

## Check F — Oversize file (6 MB resume)

**Result: PASS**

- **HTTP status:** 413
- **Response body:**
```json
{"ok":false,"error":"too_large","message":"Each file must be 5 MB or smaller.","field":"resume"}
```

- Error type: `"too_large"` ✅
- `field` key present with value `"resume"` ✅
- `/tmp/big.pdf` cleaned up ✅

---

## Check G — CORS preflight

### G1: Allowed origin (https://www.fourlegsgoodnynj.org)

**Result: PASS**

- **HTTP status:** 204 ✅
- **Access-Control-Allow-Origin:** `https://www.fourlegsgoodnynj.org` ✅
- **Access-Control-Allow-Methods:** `POST` ✅
- **Access-Control-Allow-Headers:** `Content-Type` ✅
- **Access-Control-Max-Age:** `600` ✅

### G2: Disallowed origin (https://evil.example.com)

**Result: PASS**

- **HTTP status:** 403 ✅
- No `Access-Control-Allow-Origin` header present ✅

---

## Summary

| Check | Description | Result |
|-------|-------------|--------|
| A | GET /api/public/jobs | **PASS** |
| B | Valid general application | **PASS** |
| C | Missing required field | **PASS** |
| D | Closed job number | **PASS** |
| E | Unknown form_version | **PASS** |
| F | Oversize file | **PASS** |
| G | CORS preflight | **PASS** |

**7 / 7 checks passed.** No surprises. All response shapes, status codes, error messages, and headers match the contract. The XSS canary job (2026-004) is present with its literal HTML title — it closes today so may drop off after midnight.
