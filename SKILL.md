---
name: gemini-free-trial-model-router
description: >-
  Mandatory for every Gemini and Antigravity task. Routes parent and subagent
  work by task difficulty: routine easy/medium tasks to Hydrogen Low, routine
  and regular hard tasks to Hydrogen Medium, and extra-hard or really complex
  tasks to Hydrogen High.
---

# Gemini Budget Model Router

Mandatory for every Gemini and Antigravity task, regardless of size.

## Model and Effort Routes

| Work | Gemini / Antigravity Route | Subagent `Model` Parameter |
| --- | --- | --- |
| Routine easy tasks | Gemini 4 Hydrogen (Low) | `flash` |
| Routine medium tasks | Gemini 4 Hydrogen (Low) | `flash` |
| Resource audit & lightweight checks | Gemini 4 Hydrogen (Low) | `flash` |
| Routine hard & regular hard tasks | Gemini 4 Hydrogen (Medium) | `inherit` |
| Extra-hard, really complex, and above | Gemini 4 Hydrogen (High) | `pro` |

## Active Subagent Auditing and Switching

- Actively invoke subagents via `invoke_subagent` when auditing, exploring, or switching between task difficulty tiers.
- Keep routine easy/medium audits, file surveys, and resource checks on Hydrogen Low (`flash`).
- Route routine hard and regular hard implementation to Hydrogen Medium (`inherit`).
- Escalate extra-hard, really complex, or high-risk architecture/verification to Hydrogen High (`pro`).
- Always verify the child's returned evidence before accepting work.
