# HANDOVER — ClawHunt 4632 — Gate 1 honest WIP

> **STATUS: NOT ACCEPTED / NOT COMPLETE. This is an engineering work-in-progress snapshot, not a released film.**
> Gate 0 brief material exists in the project workspace; Gate 1 (low-resolution pre-production) has **not** passed. No formal Art Director PASS/FAIL or independent Verifier acceptance exists for this snapshot. Do not describe it as 0B/0M/0m, approved, release-ready, or submitted for award/publication.

## What this repository contains

A single sanitized Blender project for the 30-second short **HANDOVER** (4 shots × 180 frames = 720 frames, 24 fps), frozen as the best available honest work-in-progress during the 2026-12-18 delivery window. The scene is a stylized, procedural character/pulse-core bedside handover: a doctor, a continuing-care robot, and a patient around a warming pulse core.

| File | Purpose |
|---|---|
| `4632_HANDOVER_v20_sanitized.blend` | Internal v20 master. Sanitized project file: Blender window-manager history bytes that could contain machine-specific paths were removed. Opening/validation and privacy scans were run on the staged master; those checks are engineering hygiene, not story or quality approval. |
| `KNOWN-LIMITS.md` | What is unfinished, what the evidence supports, what it does not, and rights status. |
| `evidence-summary.json` | Lead read-back of the capped v20 signed probe: raw measured values and explicit scope limits. |
| `review/ART-PREREAD-v19.redacted.md` | Provisional independent Art Director preread, machine paths redacted. It declares **no verdict and no candidate visual count** because no new stills were available. It refers to v19 state and is not an approval of v20. |
| `manifest.json` | Frozen file sizes and SHA-256 digests. |

## Verified identity of the frozen master

- Frozen snapshot: 2026-12-18 (Asia/Shanghai), v20 internal candidate.
- Size: 5,289,071 bytes.
- SHA-256: `cd1d2f1b6468a4e7acfea0c6ef02980417324c2f6b937b081e247e45ab84da3f`.
- Source model is a procedural Blender file with the hand-contact cushion work from the final bounded redesign. The internal raw build is deliberately **not** published because it contains machine-specific history.
- The copy in this package is the sanitized master; verify the SHA before opening. No claim is made that a Blender studio screenshot or render equals this snapshot: **no new v20 preview stills, animatic, MP4, 1080p frames, or release bundle are included.**

## What was actually established (and how narrowly)

- The production build opened in validation as a Blender project; sanitized provenance checks reported no matching machine-path/account categories. This only says the handoff opens and was cleaned. It does not certify the animation.
- A budget-capped evaluated-mesh signed probe (`probe_v20_cushion.jsonl`) produced **84 rows spanning frames 1–549** and stopped on budget (`budget_stop=true`). It is a sampled diagnostic, not the full 720-frame acceptance suite.
- Lead read those rows directly. In the evaluated sample, CT-07 (robot left hand/core) had zero reported vertex-inside depth and zero intersecting triangle pairs, with minimum mesh gap about 0.011 mm early; late in the window the minimum gap rises above 1.5 mm, so it cannot be reported as continuous qualified **soft-pad grasp**. CT-10 (patient palm/robot left dorsal side) had zero reported inside depth/triangle overlap in sampled frames 489–522 with gap varying down to about 0.053 mm. These are narrow numeric observations, not an independent Verifier PASS or proof that the artistic/contact intent is met.
- Other known issues remained unresolved or unverified in the final window. See `KNOWN-LIMITS.md`.

## Honest disposition

This repository exists because the delivery instruction required an accountable handoff even when quality gates were not reached. The honest disposition is **incomplete internal WIP preserved for inspection**, not a passing delivery. Publishing it does not convert OPEN rights/clearances into a release license and grants no license, warranty, or permission to redistribute commercially.
