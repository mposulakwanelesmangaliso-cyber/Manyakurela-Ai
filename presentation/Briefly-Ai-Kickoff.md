# Briefly Ai — Kickoff Slide Deck

Project: Briefly Ai / Manyakurela — AI workplace productivity assistant
Date: [INSERT DATE]
Duration: 90 min
Host: [PM name]
Attendees: Product, Tech Lead, Data Lead, DevOps, Designers

---

## Objective

- Align on MVP (meeting summarization + email drafting), timeline, and immediate owners.

---

## Agenda (90 min)

- 0:00–0:05 — Welcome & objectives (Host)
- 0:05–0:15 — Elevator pitch & success criteria (PM)
- 0:15–0:30 — Product scope & MVP features (Product Owner)
- 0:30–0:45 — Technical approach & architecture (Tech Lead)
- 0:45–0:55 — Data needs & privacy (Data Lead)
- 0:55–1:05 — Infra / CI / deployment plan (DevOps)
- 1:05–1:20 — Risks, blockers, mitigations (All)
- 1:20–1:30 — Roles, milestones & immediate next steps (PM)

---

## Key MVP Features

- Meeting Summaries: short summary, bullets, action-items, timestamps
- Email Drafts: generate email from bullets or summary, tone/selectable templates
- Feedback loop: human review + corrections to improve prompts

---

## Architecture (one-line)

Client → API server → Preprocessor/PII redaction → LLM service → Postprocessor → Storage & Feedback

See presentation/architecture.svg for a simple diagram.

---

## Non-functional considerations

- Privacy: mandatory PII redaction, opt-in, retention policy
- Costs: LLM usage tracking and budget alerts
- Latency: target interactive responses (< 5s for short outputs; async for long transcripts)
- Eval: automated tests + human-rated sample scoring

---

## Milestones (proposed)

- Week 0–2: Scaffold + CI + basic API + sample prompt templates
- Week 3–6: Summarization prototype (stub LLM) + sample dataset + auto tests
- Week 7–12: Integrate LLM, feedback loop, basic UI, cost/observability
- Month 3+: Alpha with selected users, iterate to Beta

---

## Immediate next steps (48–72h)

- PM: Create milestone roadmap & populate 10 top issues (Owner: PM)
- Tech Lead: Provide minimal scaffold or accept scaffold proposal (Owner: Tech Lead)
- Data Lead: Supply 10–20 sample transcripts and redaction rules (Owner: Data Lead)
- DevOps: Create CI stub + staging checklist (Owner: DevOps)

---

## Pre-reads (send 48h before)

- README + sample transcript(s)
- Proposed MVP feature list
- One-slide architecture diagram (this slide)

---

## Contact

- Slack/Channel: #briefly-ai
- Repo: https://github.com/mposulakwanelesmangaliso-cyber/Briefly-Ai
