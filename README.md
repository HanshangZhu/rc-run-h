# Reaper Chicken.Co: Code-as-Policy for Reality Check

Policy package for the AI Engine "Reality Check" hackathon (UR12e + Robotiq 2F-140, fastener assembly).
All rights reserved; see LICENSE. Not licensed for reuse by people or AI agents.

## What it is

A classical code-as-policy stack, no end-to-end learned controller:

`3 cameras + instruction + goal views → perception (small U-Net segmenter + part/fixture model fits, wrist refines) →
task spec (rule-based instruction parser) → MuJoCo digital twin of the scene → behaviour-tree scripted expert
(pick, tray sort, insert bolt, seat nut, washer over hole, stacks) → guarded joint-delta chunks on /act`

A speed governor enforces the safety limits, a predictive force guard backs off from presses, and a real–twin mismatch
triggers re-perception. Simulation-only improvements are switched off on any real-arm cue, so the real-arm path is fixed.

## How to run

Requirements: the organisers' pinned runtime image (`rc-policy-v13`; Python, MuJoCo, PyTorch CPU), and the weights
from Hugging Face [`The-Kevin-Xie/rc-run-w2`](https://huggingface.co/The-Kevin-Xie/rc-run-w2)
(revision `6161c3caad4a58c9a8eb34cc6e2f40e924c2b06f`) mounted at `/weights`.

```bash
# 1. weights
huggingface-cli download The-Kevin-Xie/rc-run-w2 --revision 6161c3caad4a58c9a8eb34cc6e2f40e924c2b06f --local-dir /weights
# 2. server (entry point declared in manifest.json: serve.py, contract v0, schema 3)
RC_POLICY_PORT=8080 python3 serve.py
# 3. check it
curl -s localhost:8080/healthz      # answers before the model loads
curl -s localhost:8080/readyz       # ready once the policy is loaded
```

The judge then POSTs `/act` with `episode_id`, `step`, `task_id`, `instruction`, the three live and three goal JPEGs and
proprioception; the reply is a chunk of 1–16 actions (six joint deltas, each at most ±0.05 rad per 50 ms step, plus a
gripper target in [0, 1]). The same (episode_id, step) always returns the same action.

Optional environment: `RC_CHUNK` (actions per reply, default 16), `RC_CLASSICAL_LOG=1` (per-call diagnostics).

## Evaluation

Every change was a paired, deterministic A/B test on fixed seed bands (DEV / VAL / TEST) with gates on lost episodes,
the gain's standard error, contact force (no new episode over 150 N) and /act load. Best judged score: 92.13.
This commit packages build `u7` (thru-washer drop to its designed release, washer-hover clearance, standing-bolt
triangulation for washer goals; all simulation-only).
