---
type: skill
id: metrics-narration
title: Metrics Narration
description: "Turning dashboard metrics into a written narrative that explains what the numbers mean, not just what they are"
tags: [Production, Metrics, Communication]
connections:
  - target: llm-service
    type: runs_on
metadata:
  estimated_duration: "3-5 minutes"
  avg_tokens: 2000
  trigger: manual
---

## Metrics Narration

This skill turns a period's raw metrics into prose a stakeholder can read once and understand. It is narration rather than summarisation: the output explains what moved, by how much, and why it matters, in the order a reader needs it.

### Core Capabilities

#### Explaining rather than restating

A metric repeated back is not a narrative. Each figure is placed against its target, its previous period and its own history, so the reader learns the direction of travel and not only the current value.

#### Trend and threshold

Movements are classified as improving, declining or stable, and separately as accelerating or steady. Crossings are called out explicitly — a target met, an SLA breached, a growth inflection — because a threshold crossed is the thing a stakeholder acts on.

#### Ordering for a reader who stops early

The narrative leads with the single most consequential movement and descends from there, on the assumption that attention is finite and the first paragraph is the one that is always read.

### Constraints

- Never present a movement without its comparison point — a number with no baseline is not a narrative
- Flag incomplete or stale metric data rather than narrating around the gap
- Do not smooth anomalies into the trend; an outlier deserves an explanation
