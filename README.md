# Beacon — AI Surgical Readiness Platform

Beacon prevents day-of-surgery cancellations by continuously monitoring surgical readiness and coordinating follow-up actions across the care team.

> **Demo Mode:** Works fully without an OpenAI API key using pre-computed results. Set `OPENAI_API_KEY` to run live.

---

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## The Platform

Beacon acts like a lighthouse for surgical teams — it continuously watches upcoming surgeries, identifies readiness risks, coordinates follow-up actions, and generates concise surgical briefings.

### Readiness Scoring

| Score | Status | Meaning |
|---|---|---|
| 85–100 | ✅ Ready | All requirements met, proceed |
| 50–84 | ⚠️ At Risk | Issues found, action dispatched, conditional proceed |
| 0–49 | 🚫 Blocked | Critical items missing, cannot proceed |

For each case, Beacon checks labs, imaging, consent forms, and specialist clearances, scores readiness 0–100, turns any gaps into targeted actions (escalations, reminders, tickets), and produces a clinical pre-operative briefing.

---

## Demo Scenarios

Four scripted cases demonstrate Beacon's full capabilities:

| Case | Patient | Procedure | Status | Score | Issue |
|---|---|---|---|---|---|
| CASE-001 | Margaret Chen | Laparoscopic Colectomy | ✅ Ready | 97 | None — all clear |
| CASE-002 | Robert Martinez | Total Hip Arthroplasty | ⚠️ At Risk | 62 | Cardiology clearance pending (CAD) |
| CASE-003 | Patricia Williams | Robotic Hysterectomy | 🚫 Blocked | 23 | Missing CBC + both consent forms |
| CASE-004 | James Thompson | TAVR | ⚠️ At Risk | 51 | Cardiac cath expired (122 days, limit 90) |

---

## Dashboard Pages

| Page | URL | Description |
|---|---|---|
| OR Schedule | `/` | All tomorrow's cases with readiness scores and a Run Beacon button |
| Readiness Center | `/readiness` | Cases organized by Ready / At Risk / Blocked with a live activity feed |
| Case Detail | `/case/[id]` | Full case breakdown: labs, imaging, consent, actions, and briefing |
| Activity Log | `/audit` | Searchable, filterable record of every readiness event |
| Executive Metrics | `/metrics` | KPI dashboard, readiness distribution, weekly trends, business impact |

---

## API Routes

| Route | Method | Purpose |
|---|---|---|
| `/api/schedule` | GET | Tomorrow's OR schedule + patient data |
| `/api/cases/[id]` | GET | Full case detail with readiness, actions, and briefing |
| `/api/run-beacon` | POST | Run the full readiness analysis across all cases |
| `/api/agents/coordinator` | POST | Turn readiness gaps into escalations, reminders, and tickets for one case |
| `/api/agents/briefing-generator` | POST | Produce the clinical pre-op briefing for one case |
| `/api/metrics` | GET | Executive KPI summary |

Example request:

```bash
curl -s -X POST http://localhost:3000/api/agents/briefing-generator \
  -H "Content-Type: application/json" \
  -d '{"caseId":"CASE-003"}'
```

If `readiness` is omitted, the routes use the demo readiness result for that case. To test custom scenarios, include a `readiness` object in the request body.

---

## Technical Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15, TypeScript, Tailwind CSS, Recharts |
| Backend | Next.js API Routes, Node.js |
| AI | OpenAI Agents SDK (`@openai/agents`), GPT-4o |
| Data | Mock JSON database (50 synthetic patients, no real PHI) |

---

## Environment Variables

```bash
# .env.local
OPENAI_API_KEY=sk-...   # Optional — required only for live runs
BEACON_MODE=demo        # Force demo mode (pre-computed results)
```

When `OPENAI_API_KEY` is not set or `BEACON_MODE=demo`, Beacon uses pre-computed results from `src/data/demo-results.json` — ensuring the demo always works reliably.

---

## Project Structure

```
src/
├── agents/
│   ├── scheduleAgent.ts      # Loads the OR schedule
│   ├── readinessAgent.ts     # Scores readiness 0–100
│   ├── coordinationAgent.ts  # Turns gaps into coordination actions
│   ├── briefingAgent.ts      # Generates the pre-op briefing
│   ├── orchestrator.ts       # Pipeline orchestration + demo mode
│   ├── agentRunners.ts       # Per-case coordinator/briefing runners
│   └── tools.ts              # Shared data-access tools
├── app/
│   ├── page.tsx              # OR Schedule view
│   ├── readiness/page.tsx    # Readiness Center
│   ├── case/[id]/page.tsx    # Case Detail
│   ├── audit/page.tsx        # Activity Log
│   ├── metrics/page.tsx      # Executive Metrics
│   └── api/                  # API routes
├── components/               # Shared UI components
├── data/                     # Mock JSON database (50 patients)
└── lib/                      # Types, utils, DB access
```

---

## Mock Data

- **50 synthetic patients** with realistic demographics, comorbidities, and allergies
- **15 OR cases** for tomorrow's schedule
- **Labs, imaging, clearances, consent** records per case
- **GLIS-RT imaging adapter** mapped into Beacon patient IDs (`PT-001`..`PT-050`) for richer imaging context
- **Pre-computed results** with full readiness analysis, coordination actions, and briefings

All data is synthetic — no real patient information.

### Optional: Rebuild GLIS-RT Derived Imaging Data

If you have an updated GLIS-RT NBIA manifest workbook, regenerate the derived imaging files with:

```bash
python3 scripts/build_glis_imaging_dataset.py \
  --input "/path/to/GLIS-RT-manifes-nbia-digest.xlsx" \
  --out-imaging src/data/glis-rt-imaging.json \
  --out-map src/data/glis-rt-patient-map.json
```
