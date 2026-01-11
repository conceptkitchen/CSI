# 🕵️‍♂️ CSI: Cyber Security Investigator
## Hackathon Coding Handoff — FINAL (AUTHORITATIVE)

---

## 1. What You Are Building (The Show Pitch)

CSI: Cyber Security Investigator is an agentic security and compliance system inspired by crime investigation shows like CSI and Criminal Minds — but built for real security teams.

In CSI:
- a security signal is a crime report,
- a case is opened,
- specialists investigate from different angles,
- evidence is collected and preserved,
- controls are enforced,
- and a case file is prepared for audit.

The “crime” is a vulnerability, alert, or threat.
The “court” is compliance (SOC 2).
The “judge” is your auditor, using platforms like Vanta or Delve.

CSI does not replace security tools or compliance platforms.
It connects them into a single, disciplined investigation loop.

---

## 2. The Core Idea (What Makes CSI Different)

Most security tools stop at findings.
Most compliance tools stop at documentation.

CSI closes the loop — and learns from it.

For every case, CSI:
1. investigates what happened,
2. applies Preventive, Detective, Corrective, and Deterrent controls,
3. produces auditor-ready evidence,
4. stores the outcome as structured memory so future cases are handled faster and better.

This is not a dashboard.
This is not a chatbot.

CSI outputs actions, evidence, and learning.

---

## 3. Why This Wins the Hackathon

CSI wins because:
- agents swarm around a shared case file, not a prompt,
- MCP makes state and decisions explicit,
- outputs look like real security work,
- compliance is first-class, not an afterthought,
- ZeroDB enables memory and learning,
- growth emerges from product usage, not marketing fluff.

Winning line:
“We treat security incidents like crime scenes — investigate, enforce controls, and produce audit-ready evidence.”

---

## 4. Core Stack (FIRST-CLASS, NOT IMPLIED)

OpenAI powers reasoning, risk analysis, control design, remediation planning, and compliance narratives.

CrewAI orchestrates agent roles, sequencing, and handoffs.

MCP provides the shared case file, enforcement boundaries, and audit trail.

Kalibr scores investigation quality.

ZeroDB stores closed cases and enables learning.

---

## 5. The Canonical Case

Critical Remote Code Execution (RCE)
Production, internet-facing API.

Input:
cases/critical_rce.json

---

## 6. The CSI Unit (Agent Swarm)

Agents do not chat.
They contribute.

Case Captain — coordination and safety
Profiler — risk and severity
Preventive Agent
Detective Agent
Corrective Agent
Deterrent Agent
Compliance Agent
Reporting Agent

---

## 7. The 4D Control Model

Prevent
Detect
Correct
Deter

A case cannot close without all four.

---

## 8. Compliance Is the Courtroom

CSI does not replace Vanta or Delve.
It feeds them clean, investigation-backed evidence.

---

## 9. Reporting

The Case File Clerk produces:
out/ticket.md

---

## 10. Human-Readable Executive Summary (NEW — Required Output)

CSI produces a human-readable executive summary for every case so non-security stakeholders can understand outcomes.

Artifact:
out/executive_summary.md

Produced by the Reporting Agent after investigation completion.

---

## 11. Mandatory Outputs

out/
  ticket.md
  executive_summary.md
  preventive.md
  detective.md
  corrective.md
  deterrent.md
  compliance.json
  proxlock_policy.yaml
  nevermined_usage.jsonl
  delve_evidence_payload.json

---

## 12. Guardrails

No exploit code.
No destructive actions.
No auto-production changes.
Rollback required.
Assumptions explicit.

---

## 13. One-Sentence Architecture

OpenAI reasons, CrewAI orchestrates, MCP holds the case file, Kalibr scores quality, ProxLock enforces prevention, ZeroDB enables memory and learning, Nevermined governs risk, and Vanta/Delve receive the evidence.

---

## 14. Definition of Success

One case runs end-to-end.
4D loop is obvious.
Learning is visible.
Compliance output is boring (good).
Judges remember the system.

---

## Final Instruction

Build CSI like a real investigation.
If it doesn’t help solve the case, prove compliance, or improve future cases — don’t build it.
