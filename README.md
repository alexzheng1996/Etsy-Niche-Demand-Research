# Etsy Niche Demand Research Skill

This repository contains the `etsy-niche-demand-research` Codex skill.

The skill helps turn broad Etsy categories into evidence-backed niche opportunities by combining long-tail keyword expansion, competitor selection, review mining, evidence grading, and opportunity scoring.

## Files

| Path | Purpose |
| --- | --- |
| `SKILL.md` | Main skill instructions and guardrails. |
| `references/keyword-workflow.md` | Long-tail keyword expansion, cleanup, table template, and scoring guidance. |
| `references/competitor-workflow.md` | Competitor selection, review mining, and opportunity scoring guidance. |
| `agents/openai.yaml` | Skill display metadata and default prompt. |

## Install

Copy this folder into your Codex skills directory:

```bash
cp -R . ~/.codex/skills/etsy-niche-demand-research
```

Then invoke it in Codex with:

```text
Use $etsy-niche-demand-research to find Etsy long-tail keywords, select competitors, and score niche product opportunities.
```

## Notes

- The skill defaults to Chinese business output unless the user asks otherwise.
- Current Etsy metrics, keyword volumes, prices, reviews, and trend signals must be verified live before being described as current or verified.
- The skill should not update Etsy listings, connect to Etsy APIs, or perform mutable marketplace actions unless the user explicitly approves.
