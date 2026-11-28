---
type: skill
id: risk-identification
title: Risk Identification
description: "Scanning product data for risks and framing each one for stakeholder attention and decision"
tags: [Production, Risk, Communication]
connections:
  - target: llm-service
    type: runs_on
metadata:
  estimated_duration: "3-4 minutes"
  avg_tokens: 2000
  trigger: manual
---

## Risk Identification

This skill reads a reporting period's data and produces a risk briefing addressed to stakeholders. It is a communication artefact, not a risk register: the question it answers is what a stakeholder needs to know and decide, rather than how a risk will be mitigated and by whom.

### Core Capabilities

#### Scanning across categories

Risks are sought deliberately across delivery, quality, market, people, financial and dependency dimensions, so that a briefing is not simply a list of whatever was most recently discussed.

#### Severity, likelihood and trend

Each risk carries a severity and a likelihood, and — because a briefing covers a period rather than a moment — a trend: new, escalating, stable or de-escalating. The trend is what distinguishes a briefing from a register.

#### Framing for a decision

Each risk is stated with what it is, why it matters in business terms, what is being done now, and whether a stakeholder decision is actually required. "For awareness only" is a useful and valid answer.

#### Reporting what improved

Risks that have de-escalated or closed since the previous period are reported alongside the open ones, so the reader sees risks being managed rather than only accumulating.

### Constraints

- Do not soften a risk to make it easier to report, and do not catastrophise one to make it salient
- State insufficient data as insufficient rather than inferring a confident assessment from it
- Never downgrade a severity because escalating it would be uncomfortable
