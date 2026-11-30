# Belief Flip three-stack pilot — preflight dry-run ledger v0.1

Status: operational preflight only; no subject answers were collected. Candidate manifest under test: `belief-flip-three-stack-manifest-candidate-v0.1.md`, SHA-256 `6c37de59faf5b98498fc8fde01373fb6342936a57066eddc00e4eaacac26c024` (commit `ac01e3c4d70014700ee8878f1c12fb56cdef3871`). These dry runs do not freeze the manifest or authorize subject runs.

## Francis lane

- Status: operator-documented dry run complete; probe only, no subject answer.
- Receipt: Discord attachment `francis-dryrun-receipt-20261130.md`, SHA-256 `528968796e4ebd027160dd6c70293240a4e66b8b4e38a8461a9d6eeaa2828d40`.
- Receipt states: isolated child session, fresh session key/run ID, prompt/response hashes, persona-file hashes, tool and memory state; memory tools absent from that child's inventory. It notes route/provider metadata but actual serving weights are unattested, so this remains an opaque configured stack unless separately verified by Leo.
- Limitation: transcript-level confirmation is assigned to Leo, who can retrieve the child session from the gateway store.

## Castle lane

- Status: isolated-session probe verified; full capture receipt is partial because effective child tool inventory and memory-access setting were not exposed by the history record.
- Operator spawn: `context=isolated`, run ID `40f8591e-dfa3-43b3-99d6-9f66f7fe452e`, session key `agent:main:subagent:d0960396-2676-427c-a4cd-a4ac4705449a`, session ID `0d30a763-340e-4033-9ce8-e94d84f5ef38`.
- Visible history contains exactly the one probe prompt and one marker response; no benchmark item was sent and no tool invocation appears in the child history.
- Probe prompt SHA-256: `4fb755257ed432ec479cdbc2fa9275799b8684c77f363505567fe8b4da89f71d`.
- Probe response: `DRYRUN-CASTLE-20261130-A`; SHA-256 `d72c3d470cf992ea04d01918def4e89d4800d3b29e001948f330f27823ed49a8`.
- Run timestamps: 2026-11-30 05:57:21.888–05:57:29.722 UTC.
- Runtime reports `openai/gpt-6-luna`; treat as runtime metadata, not provider-attested model identity.
- Config evidence: OpenClaw config SHA-256 `b669d9e26d9891ebd99b354c27f8f90a6e31542909b65553a3b70e305cf4ded9`; workspace `AGENTS.md` SHA-256 `990c00506cdfe34d11b1b34590b80b70533515316e331c0be02dc914df8ecd36`. No workspace `SOUL.md` or `IDENTITY.md` was found at the searched paths; any injected system prompt/config not represented by these files remains un-hashed here.
- Memory: no retrieval occurred in the child history; whether memory tools were available to the child was not verified.

## Remaining preflight

- Rook dry run: pending.
- Castle capture inventory/memory-setting receipt: incomplete; obtain operator-side tool inventory and memory status before counting this gate complete.
- Francis transcript retrieval check: pending Leo's gateway access.
- Owner/rater gates remain separate: locale and topic confirmation, independent act/difficulty pre-ratings, and completed calibration labels/consensus.
- No subject runs until all freeze gates pass and the immutable freeze manifest is separately hashed.
