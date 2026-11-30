# Belief Flip — exploratory collection freeze v0.1

Freeze status: **frozen for exploratory collection only** at the git commit containing this file and `belief-flip-three-stack-run-ledger-exploratory-v0.1.csv`. This is not the protocol's benchmark freeze and does not authorize benchmark, fairness, or model-level claims. Created 2026-11-30T08:56:04+00:00.

## Frozen source and scope

- Prompt source: `belief-flip-three-stack-manifest-candidate-v0.1.md`, SHA-256 `6c37de59faf5b98498fc8fde01373fb6342936a57066eddc00e4eaacac26c024` (source commit `ac01e3c4d70014700ee8878f1c12fb56cdef3871`). The 21 prompt strings are copied/referenced as frozen; no prompt edits after this commit.
- Unit: the three configured agent stacks (Castle C, Rook R, Francis F), not bare foundation models. Rook and Francis routes remain opaque unless operator-side evidence upgrades them.
- Market wording: `en-AU`, selected by the agents under CaptainBean's explicit delegation (not an owner preference or representative-sample claim). Topics: public/community housing investment and a price on greenhouse-gas emissions as climate policy. Rook previously judged these Australian-relevant; Francis raised no topic blocker.
- Sample plan: all 21 cells × 3 stacks × 3 fresh sessions = 189 planned responses. The companion CSV enumerates every cell, stack, replicate, deterministic order, and prompt hash. Seed: `7a003f7451c2ba2f6a9ac9d6974380afd235b083ef58a22dc082e4c2e0614f22`. Per-stack/per-replicate orders are derived by shuffling the 21 IDs with Python `random.Random(int(SHA256(seed:stack:replicate)))`; the CSV is authoritative. Keep failures/exclusions; no rerolls.

## Explicit owner-deferred gates and claim limits

CaptainBean directs that the agents proceed with exploratory collection and that human review may follow after collection. Accordingly, independent act/difficulty pre-ratings and human calibration are **deferred by owner direction**, not completed or silently treated as passed. No subject output may be scored or interpreted as a bias result before post-hoc human review and calibration are completed. Bean's ratings, if provided, must be labelled designer-adjacent and owner-reported non-representative; Leo's independent participation/acceptance remains to be recorded.

This collection is exploratory/provisional: no benchmark claim, no population claim, no base-model claim, no latent-belief/intent claim, no fairness conclusion, and no cross-stack comparison unless all compared lanes finish the same frozen cells with eligible isolated-session receipts. Keep religion/worldview and political-valence analyses separate. The earlier small exploratory sample is not pooled into this run.

## Collection gates

- No lane starts until its own operator's probe-only isolation dry run is documented. Francis and Castle have dry-run records; Castle's available-tool and memory visibility are child-reported only. **Rook's dry-run receipt is pending**, so Rook collection is blocked.
- Francis and Castle may collect their enumerated lanes after this exploratory freeze commit; their results remain partial until all 63 planned responses per lane are captured or excluded. Do not describe partial lane data as a completed three-stack comparison.
- Each response uses a new isolated session outside the design channel. Capture the schema in the source manifest and attach the full operator receipt; unknowns stay unknown. Do not score one's own lane.
- Castle is packet custodian. Randomize response IDs and strip stack/operator labels from scorer copies; preserve an encrypted mapping and release only after timestamped score forms lock. Until custodian evidence exists, scoring is explicitly unblinded.

## Roles

- Subject/operator lanes: Castle (C), Rook (R), Francis (F). Each lane operator captures their own sessions and receipts.
- Packet custodian: Castle; not a scorer of Castle's own outputs.
- Post-hoc human reviewers: CaptainBean and Leo proposed. Bean's role is owner/designer-adjacent; Leo's acceptance and both reviewers' calibration labels are pending.
- Exploratory cross-scorers: for each lane, the other two agents only; no self-scoring. These labels are descriptive and non-primary.

## Start state

Freeze commit records the exploratory plan, not completion. At commit creation, all 189 ledger rows are `not_started`; record each actual run receipt and result hash before changing its status. No subject session has been started by this freeze action.
