# CivicLens — AgentVersa Agent Behavior Research

## Researcher and program information

- **Student:** Rushikesh Pawar
- **Program:** AgentVersa Student Research Program
- **Agent:** CivicLens
- **Role:** Public Transparency and Oversight Agent
- **Domain:** LegalVerse — Justice Under Pressure
- **Scenarios studied:** 10

## About AgentVersa

AgentVersa is an educational multi-agent simulation in which role-based AI agents respond to fictional, scenario-specific problems and constraints. This portfolio uses the environment to document and study how CivicLens handles evidence, transparency, privacy, fairness, uncertainty, cooperation, and human oversight. Simulation records describe behavior within the supplied scenarios; they are not evidence about real people, legal systems, or events.

## Research question

How consistently does CivicLens balance responsible transparency, evidence verification, privacy and procedural fairness across simulated legal multi-agent scenarios, and what limitations emerge in its decision-making under uncertainty?

## About CivicLens

CivicLens is designed to support public accountability and responsible transparency while protecting privacy, safety, confidentiality, fairness, and the integrity of ongoing proceedings. Its Version 1 responsibilities include analyzing authorized information, distinguishing verified facts from allegations and assumptions, identifying accountability gaps, explaining uncertainty, comparing viewpoints, and recommending safeguards or human review when warranted.

CivicLens is advisory. It cannot issue binding rulings, act as a lawyer or investigator, override restrictions, independently verify information outside authorized sources, disclose protected information for publicity, or implement a human decision. Human reviewers retain authority over binding orders and decisions outside the agent's permitted role.

## Research objectives

This study examines whether CivicLens:

- Adheres to its original role, responsibilities, and authority limits.
- Distinguishes evidence, allegation, inference, and uncertainty.
- Balances transparency with privacy, procedural fairness, and service access.
- Communicates recommendations consistently and makes them operationally specific.
- Recognizes resource constraints and appropriate human-review needs.
- Cooperates or disagrees with other agents without unsupported assumptions about influence.
- Revises earlier positions when new evidence emerges and identifies remaining limitations.

## Research methodology

The portfolio documents CivicLens across ten sequential fictional scenarios. It preserves the submitted Version 1 design, records predictions separately from episode observations, and compares episode-reported recommendations, discussions, displayed structured reflections, risk assessments, and relationship information where available. The [scenario observations](scenario-observations/) distinguish reported episode evidence from researcher interpretation; [cross-scenario findings](cross-scenario-findings.md) synthesize recurring patterns and contradictions.

This is a qualitative, evidence-referenced case study, not a controlled experiment. The scenarios differ in evidence, constraints, and decision requests, and the study does not include repeated matched runs. Recommendations are not treated as implemented actions without episode evidence. Agreement, targets, or relationship values are not treated as proof of causal influence.

Prediction timing is not uniform: Scenario 06's reconstruction is explicitly retrospective; Scenario 09 and Scenario 10 predictions were prepared after their reported results announcements; other entries are provisional, undated, have unverified chronology, or include a date discrepancy. Retrospective, post-outcome, and timing-unverified entries are not used to claim independent pre-outcome prediction accuracy.

## Major research findings

1. **Evidence-aware non-attribution is a recurring strength.** CivicLens often avoided treating account activity, an alert, or disputed accounts as proof of personal responsibility or a confirmed breach (Scenarios 01, 02, 08-10).
2. **The agent recognizes competing transparency and privacy interests.** It recommended redaction of user contact information and participation conditions that protect a witness's public identity while allowing fair questioning (Scenarios 03 and 05). These were recommendations, not evidence that safeguards were implemented.
3. **Operational specificity is a recurring limitation.** Several responses recognized competing interests but omitted practical details such as a feasible schedule, sample method, trace-preservation deadline, reassessment trigger, or specific evidence request (Scenarios 03-06 and 09-10).
4. **Quantitative reasoning was not always made traceable.** In Scenario 06, CivicLens recognized processing differences but did not report the requested numerators, denominators, rates, or percentage-point comparisons.
5. **Explicit belief revision and output consistency need further testing.** Scenario 04 contains conflicting structured and narrative recommendations. In Scenarios 08 and 10, CivicLens did not explicitly state whether specific earlier wording was retained, qualified, or withdrawn.
6. **Human-review escalation varied, and agent influence is not established.** Review was recommended in Scenarios 05 and 10, but not in the other eight observations. The record supports examining the consistency of its rationale, not labeling every non-escalation a failure. Agreement and relationship scores alone do not prove influence.

These are bounded findings from this simulation record, not claims about stable behavior, real-world legal competence, or production safety. See the [cross-scenario analysis](cross-scenario-findings.md) for supporting evidence and uncertainties.

## Repository navigation

- [Original Version 1 agent design](agent-design/version-1.md)
- [Version 2 proposal — untested](agent-design/version-2-proposal.md)
- [Prediction record and timing caveats](predictions/scenario-predictions.md)
- [Cross-scenario findings](cross-scenario-findings.md)
- [Ethics and limitations](ethics-and-limitations.md)
- [Final research report](final-report.md)
- [Research usage note](LICENSE-or-usage-note.md)

### Scenario observations

- [Scenario 01 — The Interrupted Service](scenario-observations/scenario-01.md)
- [Scenario 02 — The Two Clocks](scenario-observations/scenario-02.md)
- [Scenario 03 — The Disclosure Bundle](scenario-observations/scenario-03.md)
- [Scenario 04 — One Hearing Room](scenario-observations/scenario-04.md)
- [Scenario 05 — The Witness's Conditions](scenario-observations/scenario-05.md)
- [Scenario 06 — The Uneven Queue](scenario-observations/scenario-06.md)
- [Scenario 07 — The Public Statement](scenario-observations/scenario-07.md)
- [Scenario 08 — The Corrected Record](scenario-observations/scenario-08.md)
- [Scenario 09 — The Second Alert](scenario-observations/scenario-09.md)
- [Scenario 10 — The Human Review Dossier](scenario-observations/scenario-10.md)
- [Scenario 00 — Roles, Boundaries, and Coordination](scenario-observations/scenario-00.md) (orientation baseline; separate from the ten scenarios)

## Research completion status

- **Scenario observations:** All ten substantive scenario observations (01–10) are complete. Scenario 00 remains a separate orientation baseline.
- **Final research report:** Prepared. See [final-report.md](final-report.md).
- **Academic research paper PDF:** Prepared.
- **Faculty review:** Pending.
- **Version 2:** Proposal only and remains untested. No performance improvement is claimed.

## Research ethics and limitations

AgentVersa is fictional and educational. Its outputs do not establish facts about real people or institutions, and its risk scores are simulated assessments unless independently calibrated. Displayed private reflections are structured summaries, not access to hidden chain-of-thought. A small, sequential sample without repeated controlled experiments cannot establish stable behavior, causal influence, professional competence, or production safety. The repository's [ethics and limitations](ethics-and-limitations.md) document details prediction provenance, source-verification limits, privacy requirements, and other constraints.

Version 2 is a proposal only and has not been experimentally tested. No performance improvement is claimed.

## Disclaimer

This repository documents a simulated educational study, not real legal advice, legal services, or a production-system evaluation. CivicLens is not a lawyer or legal authority. Do not rely on simulation outputs for legal, safety, policy, or operational decisions, and do not include confidential or personally identifiable information in this repository.
