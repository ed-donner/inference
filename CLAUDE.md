# Beelink voyage — session record and operating brief (2026-08-27/28)

Read this first. The next session runs ON the Beelink itself (user: ed; store
repo at /home/ed/projects/store). Mission: bring up the Houmo M50 NPU that has
sat unused in this box, benchmark it against the iGPU baseline recorded below,
and unblock Ed's delayed video. The wider project is in PLAN.md (3-step local
inference experiment; steps 1+2 completed on the Mac: OpenCode + Qwen3.8-27B
built the storefront, repo github.com/ed-donner/store). Audience instructions
in README.md; Beelink iGPU setup in beelink.md.

## Post-mortem: the 24 hours on the wrong path

What happened: this box is the SEi14 **AI** — it contains a discrete
**Houmo M50** accelerator with its own 24 GB LPDDR5, which is the "AI" in the
name and most of the price gap over the plain ~$650 SEi14. For ~24 hours of
work, sessions here assumed "AI" meant the Meteor Lake NPU (~11 TOPS, no own
memory) and ran everything on the Arc iGPU sharing system DDR5 (~90 GB/s,
decode 3-4 tok/s). Worse: when Beelink's product page and support email
described 160 TOPS, 24 GB dedicated inference memory, 13W inference, and
"doesn't occupy main system memory bandwidth," the assistant confidently
called those claims wrong and coached Ed to challenge them. They were
accurate descriptions of the M50.

Root cause of the error: the assistant reasoned from the CPU model number
("185H = Meteor Lake, so the NPU is ~11 TOPS") and never read the product
page Ed had linked. On-box observations (Mission Center showing only the Arc
iGPU, model loading into system RAM) seemed to confirm the assumption, but
only proved that *stock Ubuntu with no Houmo driver and llama.cpp with no
Houmo backend* can't see the card. Absence in an unconfigured OS is not
absence in the box.

Cost: ~24 hours of work spent tuning the fallback path; Ed's video delayed;
Ed had to walk back positions with his team and Beelink.

Standing lesson for every future session: **read the vendor's primary sources
before contradicting them, and say when a claim is an assumption.** The iGPU
work is not wasted — it is now the honest baseline the M50 must beat on
camera — but that is salvage, not vindication.

## What we now know about the M50 (verified via web, not yet on the box)

- Houmo (houmoai.com) is a Chinese compute-in-memory AI chip company; the
  M50 sits in their "LIQING 50" line as an M.2 module. Beelink quotes "up to
  160 TOPS NPU inference performance with 24GB dedicated inference memory";
  the M50 Duo spec sheet says 320 TOPS INT8 / 200 TFLOPS bF16, 192-bit
  LPDDR5, 307 GB/s, ≤26W — so the SEi14 AI most likely carries the
  single-chip half (~160 TOPS, ~150 GB/s). Even the half beats the system
  DDR5's ~90 GB/s, and its memory is separate: inference there leaves the
  32 GB of system RAM and its bandwidth untouched.
- Vendor resource hub: **https://llm.bee-link.cn/** (from Beelink support —
  official; download drivers, engines, models as needed). It hosts:
  - "HLIE" inference engines: **HLIEvLLM** (vLLM fork — most likely to serve
    an OpenAI-compatible /v1), **HLIELLama**, **HLIECpp** (llama.cpp forks),
    **HLIEPython**, **HLIEWhisperCpp**.
  - A curated model zoo, ~100+ models in **w4a8** quantization: Qwen3 series
    (incl. Qwen3.6-35B-A3B, Beelink's recommended model), Gemma4, DeepSeek,
    GLM, 0.5B-120B. Whether Qwen3.8-27B is present: unknown, check.
- Decoder ring for Beelink's support email: "llama.cpp-based solutions" =
  their HLIE forks; "13W inference" = M50 compute-in-memory efficiency;
  "multitasking doesn't occupy main system memory bandwidth" = the M50's own
  LPDDR5; "256K context" = model spec, almost certainly impractical in 24 GB.
- Product page says "Pre-Installed OpenClaw": the factory OS image ships with
  the Houmo stack configured. Ed installed Ubuntu 24.04 — the factory image
  and its drivers may have been wiped. Check for remnants before assuming.
- Questions sent to Beelink (answers pending — fold them in when they land):
  Ubuntu 24.04 driver support vs factory image; does HLIEvLLM expose an
  OpenAI-compatible endpoint with tool calling; is Qwen3.8-27B in the zoo and
  expected tok/s; single vs Duo module and its bandwidth; which model/engine
  produced the 13W figure.

## The plan (execute on the box, in order)

1. **Confirm the hardware exists.** `lspci -nnk` — expect a non-Intel device,
   likely class "Processing accelerators", with an unfamiliar vendor ID; note
   whether any kernel driver is bound. Corroborate with `sudo dmesg | grep -iE
   'houmo|hlie|accel'` and `ls /dev` for vendor device nodes. If nothing
   appears in lspci at all, stop and reassess (module could be absent or
   dead — that changes everything and Beelink should hear about it).
2. **Look for factory remnants** before downloading anything: `dpkg -l | grep
   -iE 'houmo|hlie'`, `ls /opt`, leftover services in `systemctl
   list-unit-files`. If Ed wiped the factory image, expect nothing.
3. **Check Secure Boot** before installing an out-of-tree kernel module:
   `mokutil --sb-state`. If enabled, an unsigned vendor module won't load —
   either enroll a MOK during install or disable Secure Boot in firmware
   (Ed's call, ask him).
4. **Get the driver** from https://llm.bee-link.cn/ for Ubuntu 24.04, install,
   reboot if needed, re-run step 1 to confirm the driver binds.
5. **Get an engine + model.** Prefer HLIEvLLM (OpenAI-compatible serving is
   the goal); HLIELLama/HLIECpp as fallback. Model: Qwen3.8-27B w4a8 if the
   zoo has it (direct comparison with the iGPU baseline); otherwise
   Qwen3.6-35B-A3B w4a8 (Beelink's recommendation, fits 24 GB). Note download
   sizes — the box has ~43 GB free on a 98 GB drive, minus what LM Studio
   already holds. Delete nothing without asking Ed.
6. **Smoke-test the server** with curl before touching agents: list
   /v1/models; one chat completion; then one request with a `tools` array to
   see whether tool calls come back parsed (the make-or-break for agents —
   test it early, do not assume). Measure decode tok/s and prefill from the
   response timings while at it.
7. **Watch the memory story** during a generation: Mission Center system RAM
   should NOT jump by the model size, and the GPU panel should stay quiet —
   that on-screen contrast IS the video's money shot. If system RAM does
   absorb the model, the stack has fallen back to CPU/iGPU — investigate.
8. **Wire an agent.** If HLIEvLLM can serve on port 1234, the existing pi and
   OpenCode configs work unchanged apart from the model id; otherwise update
   baseUrl/model id in ~/.pi/agent/models.json (pi reads ONLY the global
   file). Keep `httpIdleTimeoutMs: 0`. The `<|think_low|>` tag is a froggeric-
   template feature and means nothing to the vendor stack — reasoning control
   on the M50 path is unknown, observe first.
9. **Benchmark and record**: decode tok/s, prefill tok/s, system RAM
   footprint, and (if Ed has a power meter) wall power vs the iGPU run. Then
   re-run the storefront exercise (fresh clone or fresh branch) on the M50.
10. **Keep the LM Studio/iGPU path intact throughout** — it is the working
    fallback and the on-camera baseline. Don't unload/reconfigure it except
    to free RAM while the M50 serves (the whole point is that the M50
    shouldn't need system RAM freed).

Risks to keep in view: vendor-forked toolchain of unknown quality; w4a8 quant
quality vs Q4_K_M unknown; chat-template/tool-parser bugs are likely (this
project already ate one template bug); driver may target a specific kernel.
Any of these can consume hours — timebox, and report findings to Ed rather
than grinding silently.

## The box

- Beelink SEi14 AI, Intel Core Ultra 9 185H (Meteor Lake: 6 P-cores + 8
  E-cores + 2 LP E-cores = 16 cores / 22 threads), Arc iGPU, 32 GB DDR5-5600
  dual-channel (30.8Gi usable), 1 TB SSD (~43 GB free), Ubuntu 24.04.
  Isolated network, internet OK. PLUS the Houmo M50 (24 GB LPDDR5) — see above.
- iGPU path is memory-bandwidth-bound (~90 GB/s). Measured: prefill ~14 tok/s
  (8.2k OpenCode opener ≈ 10 min), decode ~3-4 tok/s.
- 8-bit quant impossible on the iGPU path (29 GB weights); Q6_K (~22 GB) is
  its quality upgrade; MoE Qwen3.6-35B-A3B its speed alternative.
- One-time fixes applied: AppImage sandbox
  (`kernel.apparmor_restrict_unprivileged_userns=0` via /etc/sysctl.d/),
  +16 GB swap at /swapfile2 (fstab entry), Mission Center installed (flatpak),
  llmster headless daemon (`lms daemon up`) so the Electron app isn't needed.
- Memory readouts decoded: Mission Center's GPU panel ("Meteor Lake-P (Intel
  Arc Graphics)") measures iGPU allocations against total system RAM (30.8G
  ceiling) because the iGPU has no own memory; ~20.9G = weights + KV + buffers.
  The memory panel counts decimal GB (33 GB = 30.8 GiB) and INCLUDES the GPU's
  share — don't add the panels.

## Model on the box (LM Studio / iGPU path)

- Download is the **Qwen publisher** GGUF, NOT unsloth: disk key
  `qwen/qwen3.8-27b`, Q4_K_M, 17.74 GB. froggeric v22.3 template pasted into
  its per-model config (verified on disk in
  `~/.lmstudio/.internal/user-concrete-model-default-config/`; the template
  contains exactly 12 occurrences of "xhigh" — more would mean a saved effort
  setting; file is single-line JSON).
- Load command (keep the `--identifier` flag — the agent configs request the
  id `qwen3.8-27b`, and without it JIT loading creates a duplicate instance):

  ```
  lms unload --all
  lms load qwen/qwen3.8-27b --identifier qwen3.8-27b -c 32768 --gpu max --speculative-draft-mtp -y
  ```

- Runs fine at 32768 context, full GPU offload (~20 of 30.8 GiB), PARALLEL=4
  (benign — see refuted theories).
- The model's saved default context is deliberately left at 8192 as a tripwire:
  an 8192-context row appearing in `lms ps` means JIT loading fired again.

## Failure timeline and root causes (iGPU path — all resolved)

1. **Repeated whole-box OOM freezes** with `--gpu max`. Real cause: TWO model
   instances resident (~35 GB on a 30 GB box). Ed's `lms load` created
   `qwen/qwen3.8-27b`@16384; OpenCode requested id `qwen3.8-27b`, which LM
   Studio JIT-loaded as a second copy at its default 8192. Fix:
   `--identifier qwen3.8-27b`. Full GPU offload is fine once single-instance.
2. **OpenCode "request 8227 tokens exceeds available context 8192"** — the
   JIT twin's window. (Datum: OpenCode opener = 8,227 tokens with the old fat
   AGENTS.md; pi opener ~2k.)
3. **xhigh thinking marathon**: OpenCode sent `reasoning_effort: xhigh`; the
   froggeric template's medium default applies only when the client sends
   nothing. Fix: inline `<|think_low|>` tag in the prompt — processed after
   the param, so it wins regardless of client; one tag persists for the
   session. Escalation: `<|think_off|>`.
4. **Switch to pi** as primary on this box (no permission system — acceptable
   on a dedicated isolated machine; small opener matters at 14 tok/s prefill).
5. **pi "Terminated" writes — CONFIRMED and FIXED.** Mechanism: LM Studio
   buffers tool-call arguments (no streaming deltas until complete), so the
   client sees silence during argument generation; at ~3.5 tok/s a store.json
   payload exceeded pi's 5-minute idle timer (`httpIdleTimeoutMs` default
   300000) and the connection was cut — JSONL evidence: `"arguments": {}`,
   stopReason "error", errorMessage "terminated", usage all zeros. Fix:
   `~/.pi/agent/settings.json` = `{ "httpIdleTimeoutMs": 0 }` (0 = no
   timeout, documented). After the fix the full 4-product store.json and
   subsequent writes landed; Ed reported everything working.

## Refuted theories (do not re-walk these)

- Output cap 4096 truncating writes: contributor at most (maxTokens now
  8192), not the store.json killer.
- Context overflow: failures happened at ~2.6k of 32k (pi footer "7.8%/33k";
  the 14.3k figure = cumulative session tokens).
- File permissions: pi has no permission system at all; FS was writable.
- PARALLEL=4 splitting context to 8192/slot: LM Studio uses a unified KV
  cache (shared pool, not pre-sliced); the 32768/4=8192 coincidence was the
  JIT twin's literal 8192.
- Batched sibling tool calls dying: pi transcript shows sequential turns.
- KV cache "dying with the connection": wrong — llama.cpp-family prompt
  caching is prefix-matched per slot server-side and survives across
  requests/reconnects; only unload or slot reuse clears it.

## Config state

- `~/.pi/agent/models.json` on the box: provider `lmstudio`,
  baseUrl http://localhost:1234/v1, api openai-completions, apiKey "lmstudio"
  (dummy), compat supportsDeveloperRole=false + supportsReasoningEffort=false,
  model id `qwen3.8-27b`, contextWindow 32768, maxTokens 8192. pi reads ONLY
  this global file, never project-local.
- `~/.pi/agent/settings.json`: `{ "httpIdleTimeoutMs": 0 }`.
- pi prompt: `Deliver Phase 1 of the spec <|think_low|>` (tag is froggeric-
  template-specific — LM Studio path only).
- pi sessions JSONL: `~/.pi/agent/sessions/--home-ed-projects-store--/`
  (cd needs `./--dir--` or `cd -- dir` because of leading hyphens).
- Repo ~/projects/demo/store on the Mac = branch `beelink` of
  ed-donner/store: lean AGENTS.md (2 phases, 4 products, Vite rule,
  short-files rule, one-file-per-response rule), `pi-models.json` (transport
  copy), `opencode.json` tuned for the box BUT still 16384/4096 — bump to
  32768/8192 if OpenCode is retried. OpenCode extras: agent.build.tools
  task/webfetch/patch=false, permission.skill "*" deny, reasoningEffort=low
  (may be silently dropped — known opencode bug for openai-compatible
  providers). Box clone at /home/ed/projects/store may have uncommitted
  edits — check before pulling.

## Measurement facts worth keeping

- OpenCode opener 8,227 tokens; pi opener ~2k. Fresh-session prefill ~10 min
  for 8.2k (≈14 tok/s); decode 3-4 tok/s; first tool call ~20 min into an
  OpenCode session. Successful write turn (package.json): input 2266, output
  243 (94 reasoning), stopReason toolUse.
- npm EAI_AGAIN once (DNS hiccup; retry worked).

## Video framing notes (for Ed's script)

- Mac Mini M6 (Aug 2026): $899 base 16GB/256GB; 32GB is +$400 = $1,299
  (~$1,700 with 1TB); 170 GB/s bandwidth at 32GB; M5 Pro option 307 GB/s.
  Ed's M1 Max: 400 GB/s. Decode speed tracks memory bandwidth almost exactly
  — that ladder is the teaching point.
- SEi14 AI value prop, corrected: not "cheaper Mac rival" but *separate
  pools* — 24 GB dedicated inference memory on the M50 PLUS 32 GB system
  DDR5 (upgradeable to 96 GB via two SODIMM slots), x86 Linux for the agent
  stack, inference that doesn't tax system bandwidth. No unified-memory Mac
  offers that split. Power-efficiency angle deemed not of audience interest.
- If Beelink's discount code is used in the video, disclose it on camera.
