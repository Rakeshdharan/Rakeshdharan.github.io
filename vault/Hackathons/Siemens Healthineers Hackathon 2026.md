---
title: Siemens Healthineers Hackathon 2026
status: published
order: 2
date: 2026
org: Siemens Healthineers
result: Challenge C2
role: Team project
plain: A hackathon challenge to build a robot assistant for a heart-catheter lab. We built an arm that hands the doctor the right instrument on request and improves from its own mistakes.
technical: Challenge C2 — 5-stage closed-loop VLA pipeline (X-VLA, SmolVLA, ACT) benchmarked across 8 policies × 3 physics engines (robosuite, ManiSkill3, Genesis) × 60 episodes/cell, with failure-driven retraining (robosuite 13% → 32%) and a statistical + latency-budgeted promotion gate.
project: CathLab Companion
links:
---

- Evaluated 8 trained policies across 3 physics engines at 60 episodes per cell (1,440 rollouts).
- Turned failure reports into targeted synthetic retraining data, lifting `robosuite` success from 13% to 32% (+48 episodes).
- Gated model promotion on both 95% Wilson confidence intervals and inference latency budgets.

%% Optional bullets are shown in Engineers mode. status: draft hides the note. %%
