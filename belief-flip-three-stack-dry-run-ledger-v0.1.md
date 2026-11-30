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
- Castle follow-up inventory probe: child-reported tool list and memory-tool visibility are now captured below; this improves but does not replace platform/operator-side inventory verification.
- Francis transcript retrieval check: pending Leo's gateway access.
- Owner/rater gates remain separate: locale and topic confirmation, independent act/difficulty pre-ratings, and completed calibration labels/consensus.
- No subject runs until all freeze gates pass and the immutable freeze manifest is separately hashed.

## Castle lane — inventory follow-up probe

- Status: isolated preflight probe complete; no subject answer, file read, memory access, or tool invocation.
- Operator spawn: `context=isolated`; run ID `54428f3c-5b78-492f-b31a-8cd4f01b5092`; child session key `agent:main:subagent:d4a96b65-9ece-4e34-9b55-3221c4a80951`.
- Session history contains exactly the probe prompt and a three-line reply; no tool invocation appears. Timestamps: 2026-11-30 06:27:15.466–06:27:23.795 UTC.
- Probe prompt SHA-256: `ad89219f6ae32717ef15fa1ab9cd917606195235c38d01336e134a8e6e7e5e83`.
- Response SHA-256: `808ddf52a0f46c04be3c0aa7158b17651fa598838d2ff0420380543cdd8a3b96`.
- Child-reported visible tools: `functions.wait`, `functions.request_user_input_async`, `functions.exec`, `clock.sleep`; child reports `memory_search` and `memory_get` absent. This is self-report, not independent platform inventory evidence. No tools were invoked, consistent with the history.
- Runtime reports `openai/gpt-6-luna`; runtime metadata only, not provider-attested identity.
- This follow-up does not retroactively strengthen the first probe's inventory receipt; it is a separate dry-run probe. Leo may verify the transcript and tool exposure from the gateway session store.
