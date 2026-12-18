# Known limits — 4632 HANDOVER / v20 WIP

## Gate and review status

- **Gate 1 has not passed.** The independent Art Director did not formally review v20 pictures; their provisional preread saw no new low-res stills and reported no B/M/m count. That is not zero blockers.
- **No independent Verifier PASS or 0B/0M/0m certificate exists.** Final reports were not produced when parallel helpers became unavailable. This README is Lead disclosure, not a substitute independent sign-off.
- Gate 2 freeze/packaging, any 1080p final render, final manifest, and public release were not reached or authorized by this package.
- The earlier stylized EEVEE/Workbench images came from a superseded binding and are not valid evidence for v20. They are intentionally absent.

## v20 evidence scope

- Validation (`VALIDATE_OK`) and provenance reports apply to the sanitized v20 master and cover file integrity/opening/hygiene only.
- `evidence-summary.json` is derived from an 84-row, capped probe through frame 549. It is not all 720 frames, not every contact window, and not a full-body mesh certification. Zero reported inside depth is limited to the implemented closed watertight targets; it is not proof against every possible open-mesh edge case.
- The probe uses evaluated mesh/BVH diagnostics; some vertex-sampling depth values are not a continuous exact penetration-distance field. No engineering evidence here should be inflated into “perfect”, “collision-free”, or “film accepted”.
- CT-07: although the sample detects cushion-related contact and no inside/tri-overlap in that check, the palm was still far from a palm-supported cradle earlier in development; late sampled hand–core gap rises >1.5 mm. Contact role/intent and whole-window hold are not demonstrated by these rows.
- CT-10: sampled gap was within tolerance and overlap/inside depth was zero, with a very small clearance near frame 514. That does not settle every transition or independently validate the designed soft dorsal contact. Earlier v19 had a measurable penetration at the new cushion; v20 was tuned smaller, so robustness margin is thin and must be independently retested, not assumed.
- Transition frames for releasing/re-grasping the handle and for moving the core away from the robot hand, and self-dock/handle/petal clearance, were not all certified in the final probe. Known historical failure windows motivate explicit rechecking rather than extrapolation from clean sampled poses.
- CT-08: earlier snapshots showed petal closure/docking later than the intended lock frame, plus an unnatural one-frame retreat hack. The final trajectory was not granted full-window acceptance.
- CT-11: prior measured snapshots had residual blanket interpenetration with torso/shoulder/arm/wrist regions. Numerical depth below a soft threshold did not erase triangle overlap; geometry cleanup and full-window proof remained open.
- CT-05: the doctor-left-hand/core interaction had been changed/retimed in late redesign, with the original pinch still failing earlier. Whether the revised action reads as intentional care rather than avoidance is an open art/product decision, not a silently waived requirement.
- CT-09: sampled resting palm-to-blanket contact was treated as single-surface light support, not a two-sided grasp; free-flight portions are intentionally separated. Full-window physical contact semantics remained for review.
- Other acceptance items (whole-body/forearm/environment self-intersection, all animation/IK runtime behaviour, complete camera occlusion/coverage, exposure/highlight limits, accessibility and motion quality across all frames) were not independently closed.

## Art risks not adjudicated on v20

The independent provisional preread flagged questions to check on actual new pictures: whether warm light carries the story; readability of doctor/patient/robot visor acting; whether the look reads as solemn rainy-night care rather than bright toy/candy; weight and posture rather than posed hands-on-hips confidence; framing/focus on the core and faces; visible cushion protrusion or sudden hand changes; and title typography/breathing emphasis. These were risks, not graded findings. No v20 picture was reviewed, so none can be recorded as resolved or as a confirmed count.

## Rights and data

- Rights/contract/clearance status is **OPEN**, not cleared by this upload. No license is granted. Evaluation access is not authorization for commercial redistribution or release.
- Only the sanitized project master and newly written Lead handoff notes plus a redacted provisional preread are included. Internal raw builds, render logs, tool caches, credentials, local machine paths, and machine-specific history are deliberately excluded.
