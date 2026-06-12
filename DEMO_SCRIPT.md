# Beacon Demo Script

## Setup (30 seconds before demo)

```bash
npm install
npm run dev
```

Open http://localhost:3000

---

## Demo Flow (~5 minutes)

### 1. OR Schedule View (60 seconds)

**Say:** "Beacon is monitoring tomorrow's OR schedule. It's 5:45 AM, and the surgical team is about to start their day."

- Point to the date header — tomorrow's date
- Show the full table: 15 cases, mixed statuses
- **Click "Run Beacon"**
- Watch the progress bar — Beacon reviews every case
- After completion, the table populates with scores and status badges

**Key talking point:** "In under a minute, Beacon reviewed all 15 cases, caught every readiness gap, and dispatched the follow-up actions — before a single surgeon walked in."

---

### 2. Readiness Center (60 seconds)

**Navigate to: Readiness Center**

**Say:** "This is the command center view. The OR coordinator sees at a glance which cases are clear and which need immediate attention."

- Show three columns: **9 Ready | 4 At Risk | 2 Blocked**
- Highlight the blocked cases in red — "These two cannot go to the OR today"
- Show the **Readiness Activity** feed on the right — scroll through it
- Point out a specific event: "Beacon caught that Patricia Williams has no CBC and unsigned consent, and immediately escalated it."

---

### 3. Case Detail: CASE-003 — Blocked (90 seconds)

**Click on Patricia Williams (CASE-003)**

**Say:** "Let's look at why this case is blocked."

- Show the patient header: **Score 23/100 — BLOCKED** badge in red
- Show missing items section:
  - "CBC — never ordered, despite documented anemia. This is a hard stop."
  - "Coagulation panel — missing for a major gynecologic oncology surgery"
  - "Both surgical AND anesthesia consent forms — unsigned. Patient never came to pre-op clinic."
- Scroll to Coordination Actions:
  - Escalation to Dr. Elena Patel: "CASE BLOCKED — three critical items missing, please contact patient immediately"
  - Pre-op coordinator notified
  - OR scheduling held the OR-2 slot for contingency

**Click "Surgical Briefing" tab:**
- Show the clinical narrative — written in medical language
- "Beacon generated this in seconds. A pre-op coordinator would typically spend 20-30 minutes writing this."

---

### 4. Case Detail: CASE-002 — At Risk (60 seconds)

**Navigate back, click Robert Martinez (CASE-002)**

**Say:** "This is a more nuanced case — not fully blocked, but at risk."

- Show **Score 62/100 — AT RISK**
- Show the single missing item: "Cardiology clearance — pending since 3 days ago. Patient has CAD and needs clearance before THA."
- Show the escalation action: "Beacon messaged cardiology directly — 'Required before 06:00 tomorrow'"
- "If clearance comes in overnight, this case proceeds on time. If not, Dr. Torres has already been notified to activate his contingency plan."

---

### 5. Case Detail: CASE-001 — Fully Ready (30 seconds)

**Click Margaret Chen (CASE-001)**

**Say:** "And this is what success looks like."

- Show **Score 97/100 — READY**
- No missing items — "All requirements met" green banner
- No coordination actions needed
- Show the briefing — clean, concise surgical summary

"Margaret's surgery starts at 7:30. Her team walks in knowing everything is in order."

---

### 6. Executive Metrics (30 seconds)

**Navigate to Executive Metrics**

**Say:** "For leadership, Beacon surfaces the business impact."

- Point to: **Cancellation Risk** — "Two cases can't proceed; the system caught it early enough to fix"
- Point to: **OR Time Protected** — "Early detection means rescheduling can happen, not last-minute cancellation"
- Point to: **Actions Dispatched** — "Automated. No manual effort from the OR coordinator."
- Show the cost savings: estimated OR cost protected

---

## Key Messages

1. **Speed:** Beacon reviews every case in under a minute. A human team takes hours.
2. **Completeness:** Every case, every time. No manual gaps.
3. **Clinical precision:** Beacon understands protocol rules (e.g., TAVR requires cardiac cath <90 days).
4. **Actionable:** Every issue triggers an appropriate action — not just an alert.
5. **Explainable:** Every readiness decision is recorded and visible in the Activity Log.

---

## Common Questions

**"How does it know the clinical rules?"**
> Beacon is given detailed clinical logic — specific lab validity windows, procedure-specific requirements, and severity scoring — and applies them against each patient's record.

**"What if there's no API key?"**
> Beacon runs in demo mode using pre-computed results. Same UI, same experience. In production, it runs on each review cycle.

**"How would this integrate with real EHR systems?"**
> Data access currently uses a mock JSON database. In production, each data lookup would call the EHR API (Epic, Cerner) or document management system. The readiness logic doesn't change.

**"Can Beacon actually send messages?"**
> In this demo, coordination actions are generated and marked as "sent." In production, actions connect to Epic In Basket, Slack, PagerDuty, or the hospital's paging system.
