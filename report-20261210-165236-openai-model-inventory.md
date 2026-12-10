# OpenAI Model Retirement Inventory — Shelter App

**Date:** 2026-12-10  
**Scope:** Read-only inventory of retiring model IDs (shutdown Jan 14, 2027)  
**Searched:** `server/src/*.ts`, `.env*`, secrets JSON — entire repo excluding node_modules/dist  

---

## 1. Call Sites — All Retiring Model IDs

### File: `server/src/attributeParser.ts` — 8 call sites, all `gpt-4o` (bare, no dated snapshot)

| Line | Function | Use | Params |
|------|----------|-----|--------|
| 137 | `parseBehaviorNotes()` | Extract structured behavior notes from caregiver transcripts | temp 0.3, response_format: json_object, no max_tokens |
| 181 | `parseAdopterPreferences()` | Extract adopter preferences from coordinator summaries | temp 0.3, response_format: json_object, no max_tokens |
| 311 | `generateAnimalBio()` | Generate EN bio (long or short) from structured animal data + transcripts | temp 0.7, response_format: json_object, no max_tokens |
| 402 | `regenerateSingleBio()` | Regenerate a single bio field (long or short) | temp 0.7, response_format: json_object, no max_tokens |
| 435 | `translateBioToSpanish()` | Translate EN bio text to Spanish | temp 0.3, no response_format (plain text return), no max_tokens |
| 487 | `translateApplicationFields()` | Translate adoption application fields EN→ES | temp 0.3, response_format: json_object, no max_tokens |
| 538 | `translateFieldsToSpanish()` | Generic field translation EN→ES | temp 0.3, response_format: json_object, no max_tokens |
| 587 | `translateVolunteerFields()` | Translate volunteer form fields EN→ES | temp 0.3, response_format: json_object, no max_tokens |

### File: `server/src/transcriptionService.ts` — 1 call site

| Line | Function | Use | Params |
|------|----------|-----|--------|
| 36 | `transcribeAudio()` | Whisper audio transcription (caregiver voice notes) | model: `whisper-1`, response_format: verbose_json |

### NOT retiring (reference)

`server/src/server.ts` lines 5969, 6076, 6561, 9973 all use `claude-sonnet-4-6` (Anthropic) for matcher/searcher ranking. These are unaffected.

---

## 2. Models NOT Found

| Model | Found? |
|-------|--------|
| `gpt-4o-mini` | ❌ Not used anywhere |
| `gpt-4.1` | ❌ Not used anywhere |
| `gpt-4.1-mini` | ❌ Not used anywhere |
| Any dated snapshot (`gpt-4o-2024-08-06`, `gpt-4o-2024-11-20`, etc.) | ❌ Not used anywhere |

---

## 3. Fine-Tune Check

**No.** Zero `ft:gpt-4o` or `ft:gpt-*` references anywhere in the codebase. All 8 call sites use the bare `gpt-4o` model string. No retraining needed.

---

## 4. Transcription Path

The `/api/caregiver/transcribe` path (via `transcriptionService.ts:36`) uses **`whisper-1`** — the dedicated Whisper ASR model, NOT a `gpt-4o-*-transcribe` or `gpt-4o-audio-*` model. `whisper-1` is on a **separate deprecation timeline** (not part of the Jan 14 or Jan 20 shutdowns announced for gpt-4o and audio models).

---

## 5. Where Model IDs Live

**All hardcoded as string literals.** There is no config file, environment variable, or secrets-file model setting.

| Location | Count | Model |
|----------|-------|-------|
| `server/src/attributeParser.ts` — inline `model: 'gpt-4o'` | 8 | gpt-4o |
| `server/src/transcriptionService.ts` — inline `model: 'whisper-1'` | 1 | whisper-1 |
| `shelter-secrets.json` | 0 | Only has `openai.apiKey` |
| `.env` / `.env.*` | 0 | No env files exist |

**Migration surface: 1 file for the gpt-4o retirement** (`attributeParser.ts`, 8 string replacements). `whisper-1` is a separate timeline.

---

## 6. Data-Layer Reference

`localDatabase.ts:1457` has `generatedBy: string; // 'gpt-4o', 'human', 'sm_copy', 'translation', etc.` — this is a **comment only**, not a model call. However, the `animal_bios` table stores `'gpt-4o'` as a data value in the `generated_by` column for existing bios. A migration may want to update this column value for new bios but existing rows can stay as-is (they record historical provenance).

---

## Summary

| Concern | Status |
|---------|--------|
| Total retiring call sites | **8** (all `gpt-4o` in `attributeParser.ts`) |
| Fine-tuned models | **None** |
| Whisper path | `whisper-1` — separate timeline, not Jan 14 |
| Config/env indirection | **None** — all hardcoded |
| Files to change | **1** (`attributeParser.ts`) for model swap |
| gpt-4o-mini / gpt-4.1 / gpt-4.1-mini | **Not used** |
