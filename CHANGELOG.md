# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project follows Semantic Versioning.

## [Unreleased]

### Added

- Added OpenAI `gpt-6.3-astra` to the `opencolab ignite` curated model list, at the top as the smartest OpenAI option, and to the `provider.ts` reasoning-effort capability map with `low|medium|high|xhigh|max` and default `high`, the levels OpenAI documents for it. `gpt-6-astra` stays in the list and the map, and the OpenAI default stays `gpt-6-sol`. Its persistent reasoning mode is not exposed, because that mode requires omitting the effort parameter and OpenColab always sends one.
- Added OpenAI GPT Image support to the shared image skill and an image-model choice to `opencolab ignite`. The skill's runner now calls either Google Gemini or OpenAI, picking the provider from the model name (`gpt-image-*` and `chatgpt-image-*` go to OpenAI, everything else to Gemini). Inputs turn an OpenAI request into an edit, and OpenAI-only options are exposed: `--size`, `--quality`, `--background`, `--output-format` (including animated `gif` and vector `svg`), and `--count`. With OpenAI models, `--aspect-ratio` maps to the closest standard size, so the same command works under either provider; options for the other provider are ignored with a warning. Ignite's optional section now asks for the image model from a curated list (`gemini-nano-banana-2.1`, `gemini-3-pro-image`, `gemini-3.1-flash-lite-image`, `gpt-image-2.6-sunburst`, `gpt-image-2.6-flare`) and saves it as `IMAGE_GEN_MODEL` in `.env.local`, keeping an existing value as the default. When an OpenAI image model is chosen and `OPENAI_API_KEY` is missing, it offers to save the key, because ChatGPT/Codex OAuth login does not cover the image API.

### Changed

- Renamed the shared `nano-banana` skill to `image-gen` (`projects/SKILLS/image-gen/`, runner `scripts/image_gen.py`), since it is no longer Gemini-only. Skills are discovered by directory, so agents see the new name on their next prompt; notes in an agent's own memory that point at the old path need to be updated by hand. The runner resolves its model from `--model`, then `IMAGE_GEN_MODEL`, then the legacy `NANO_BANANA_MODEL`, so an existing override keeps working after upgrade.
- Bumped the default image model from Nano Banana Pro `gemini-3-pro-image-preview` to Nano Banana 2.1 `gemini-nano-banana-2.1`, Google's current recommended image model.

### Fixed

- Fixed the image runner saving to `artifacts/nano-banana/` when no `--output-prefix` was given, which contradicted the skill's own rule to save under `images/`. The default is now `images/image-gen-<timestamp>`.

## [0.2.16] - 2026-10-22

### Added

- Added one Telegram bot per project. Telegram bots now live in an installation-scoped `telegramBots` registry in `opencolab.json`, each bound to exactly one project with its own chat, pairing state, and token env var; a message to a bot is answered by that bot's project and target agent regardless of `activeProjectId`, so switching projects means opening a different chat instead of running `/projects` and moving global state. New `opencolab telegram bot add|list|show|bind|pin|unbind|enable|disable|remove|pair|test` plus `opencolab telegram commands sync [--id <bot>|--all]`; `opencolab setup telegram*` stays supported as an alias over the `default` bot. Three single-instance assumptions were removed to make this work: the installation-wide `state.telegram` config became the registry, the single `TELEGRAM_BOT_TOKEN` read inside the transport became an explicit `TelegramBotContext` threaded through every sender and live-status session (no module in `gateway.ts` resolves a token from ambient state any more, and there is deliberately no fallback between bots), and `handleQueuedWebhook`'s `getActiveProject(state)` became bot-scoped target resolution passed explicitly into provider execution, conversation memory, inbound-file staging, and outbound file resolution. The gateway now runs one polling loop per enabled bot with its own offset and `getMe` check, tags every update with the `botId` of the loop or webhook path that received it (never from the payload, which would make chat authorization spoofable), stops only the failing bot's loop on a revoked token, and picks up registry changes made by another process without a restart. Webhook ingestion gained `POST /api/telegram/webhook/<bot_id>`. `/agents` in a project-bound chat now sets that bot's own target agent without touching `project.activeAgentId` or `activeProjectId`, `/projects` there is informational, and a new `/whoami` reports the chat's bot, project, and agent. Provider turns for one agent serialize across bots, chats, web chat, and heartbeat, because they share the same session files. Heartbeat digests and workflow notifications became project-addressed: they go to the bot bound to that project and are skipped with a log line when none is, rather than being delivered into another project's chat — `opencolab telegram bot list` prints each project's notification owner, or `none`, so the gap is visible. Tokens are validated with `getMe` before any binding is persisted, stay only in `.env.local` under each bot's own key (`TELEGRAM_BOT_TOKEN_<BOT_ID>`, with the `default` bot keeping the bare `TELEGRAM_BOT_TOKEN`), and a value that looks like a raw token is rejected if it appears where an env var name belongs. Design record in `docs/multi_bot_project_routing_spec.md`; normative contract in `docs/spec.md` sections 2, 3, 4, 6, 7.1, 8, 10, 13.11, and 14, synced into `README.md` and `AGENTS.md`.

- Added the current Anthropic and OpenAI models to the `opencolab ignite` curated model lists and the `provider.ts` reasoning-effort capability map. Anthropic onboarding now offers `claude-fable-5-1`, `claude-opus-5-5`, `claude-sonnet-5`, and `claude-haiku-4-5`; OpenAI onboarding now offers `gpt-6-astra`, `gpt-6-sol`, and `gpt-6-luna`, keeping `gpt-5.6-sol` as the previous-generation pin. The five new effort-capable models each expose `low|medium|high|xhigh|max` with default `high`, matching the existing Claude-runtime convention and the `docs/spec.md` requirement; OpenAI documents `medium` as the per-model default for `gpt-6-sol` and `gpt-6-luna`, but OpenColab sends effort explicitly and keeps `high` for routed agentic runs. The `none` level those two models accept is not offered, since a routed research agent should always reason. `claude-haiku-4-5` intentionally gets no capability entry: it predates the effort parameter and still uses manual extended thinking, so `claude --effort` is rejected for it, and an absent entry is what correctly keeps the flag off the argv.
- Added the missing `claude-opus-4-7` entry to the `anthropic` reasoning-effort capability map. It had been the shipped Anthropic provider default and an `ignite` option since 0.2.x, but was never registered, so selecting it offered no reasoning-effort choices and routed runs silently dropped `--effort`.

### Changed

- Migrated `opencolab.json` to schema version 3 for the Telegram bot registry. The migration is version-gated, runs on load, and is derived entirely from existing state, so the remote install upgrades itself with no manual file edit: a v2 config's `telegram` block plus `activeProjectId` becomes exactly one bot with id `default`, `scope: "floating"`, and `tokenEnvVar: "TELEGRAM_BOT_TOKEN"`. `floating` is deliberate — the migrated bot keeps following the active project and keeps the legacy `/projects` and `/agents` global-switch behavior, so **nothing observable changes on upgrade**: same chat, still paired, no re-pairing. Pinning is an explicit `opencolab telegram bot pin --id default`, which `opencolab setup telegram` and `ignite` both offer. A v2 config with no configured chat migrates to no bots at all rather than inventing one. Top-level `telegram` is now written as a read-only projection of the default bot and marked deprecated: it exists so a downgrade to a pre-registry binary keeps working, is never read by current code, and is removed next release along with the `resolveTelegramBotToken()` shim and the Studio scalar. Normalization repairs the registry on every load — malformed entries are dropped, a binding to a deleted project is disabled rather than repointed (and reported as orphaned), a deleted pinned agent is cleared so routing falls back to the project default, and conflicts over a project, a `tokenEnvVar`, or a Telegram bot id disable the losing bot deterministically by sorted id. Conflicting _binds_ are rejected outright with an error naming the existing bot, since a CLI caller can be told. Studio health gained a `telegramBots` array carrying no chat ids and no tokens.
- Bumped the repo-managed default models: Anthropic `claude-opus-4-7` -> `claude-opus-5-5`, OpenAI `gpt-5.5` -> `gpt-6-sol`. The OpenAI bump is a correctness fix, not just a refresh: the Codex CLI has dropped `gpt-5.5` and below from its model registry, and those ids now fail with "not supported when using Codex with a ChatGPT account". `gpt-5.6-terra` was likewise removed from the curated list because it is leaving the Codex registry with `gpt-6-sol` named as its replacement. Only new setups and configs that stored no model pick the new defaults, because provider migration matches and rewrites `cliCommand`/`cliArgs` and never rewrites a stored `model` — an agent already pinned to `gpt-5.5` keeps that id and must be repointed through `ignite` or `opencolab setup model`. The superseded `gpt-5.6-terra`, `gpt-5.6-luna`, and `gpt-5.5` capability entries are deliberately retained so an agent still pinned to one does not lose its effort setting. OpenRouter is untouched: its default stays `openai/gpt-5.5` and its curated list is unchanged. Updated `docs/spec.md` first, then synced `README.md` and `docs/install_prompt/install_prompt.md`, which walked new installs onto the now-superseded `claude-opus-4-7`.

## [0.2.15] - 2026-08-06

### Fixed

- Fixed `spawn ENAMETOOLONG` on the `pi` runtime (xAI, OpenRouter, Kimi), which broke routed runs outright on Windows once an agent had accumulated enough history. `PI_WORKSPACE_ARGS` passed the entire pi system prompt as an argv value (`--append-system-prompt {system_prompt}`) plus the user turn as a trailing positional. That prompt is assembled by `buildPiSystemPromptForInput` from the agent md files, `BUILTIN_TOOLS_CONTEXT`, the skills lists, `MEMORY.md`, the previous-day summary, and the last 8 working-memory turns, so it grows with use until the command line crosses the OS cap — 32 KiB on Windows (`ENAMETOOLONG`), roughly 128 KiB per argument on Linux (`E2BIG`). This is the same failure `039401d` fixed for the `claude` and `gemini` runtimes by moving the prompt to stdin; the pi arg set predates that change and never got it. The defaults now keep both halves out of argv: the system prompt is staged in a temp file under the agent's `.opencolab-provider-output/` and passed as `--append-system-prompt <path>` (pi's `resolvePromptInput` reads file contents when the value names an existing file), and the user turn is piped over stdin (pi's `readPipedStdin`/`buildInitialMessage` prepend it to the initial message). `provider-agent.ts` resolves a new `{system_prompt_file}` token, owns that file's lifecycle including cleanup on error, timeout, and abort, and now picks the stdin payload explicitly — the user turn alone when the system prompt travels by file, so the agent context is not duplicated across both channels. Both previously-shipped pi arg sets (the current one and the older pre-`--mode json` one) are registered as `migratableCliDefaults` on all three providers, so a stored `opencolab.json` is upgraded on load rather than left on the broken shape; a config hand-edited away from either signature will not match and should be re-seeded with `opencolab setup model`. The `ENAMETOOLONG` remediation message is now runtime-aware instead of telling pi users to remove a `{prompt}` token their args never had. `buildProviderInvocationArgs` still inserts `pi --thinking <level>` ahead of a positional user message when a custom arg set has one, and simply appends it for the new defaults. Added an end-to-end runtime test driving `ProviderAgent` with a stand-in CLI that asserts stdin holds exactly the user turn, the staged file holds the system prompt, argv stays far below the Windows cap, and the temp file is removed afterward, plus migration tests for both legacy arg sets across all three providers. Recorded the general "no prompt text in argv" requirement and the pi file/stdin contract in `docs/spec.md`, which the earlier claude-side fix never wrote down.

## [0.2.14] - 2026-08-06

### Added

- Added native reasoning-effort selection for pi-backed providers, covering OpenRouter `deepseek/deepseek-v4-pro` and `deepseek/deepseek-v4-flash` (`high` and `xhigh`, default `high`). `buildProviderInvocationArgs` now injects `pi --thinking <level>` ahead of the trailing positional user-message argument, mirroring the existing codex (`-c model_reasoning_effort=`) and claude (`--effort`) branches; the flag is injected at invocation time and never persisted into `cliArgs`, so no config migration is needed and existing agents keep pi's own default until `opencolab setup model` or `ignite` is re-run. Only levels the model actually distinguishes are offered because pi clamps unsupported thinking levels silently instead of failing. Design notes and host-side verification steps are in `docs/pi_reasoning_effort_spec.md`.

### Changed

- Replaced the `opencolab ignite` OpenRouter option `~deepseek/deepseek-v4-flash-latest` with `deepseek/deepseek-v4-flash`, and moved the DeepSeek entries to pro-then-flash order. The floating `~<vendor>/<model>-latest` alias is absent from the `pi` model catalog, so pi resolved it through its custom-model fallback: the run inherited the catalog default model's metadata (262K context window instead of the model's real 1M) and, with no `thinkingLevelMap`, could not honor `xhigh` at all. Using the catalog id restores the real context window and makes reasoning-effort selection truthful. Agents already configured on the alias keep it — `ignite` still lists a configured model that is not in the curated set — and switch by picking the new option.

## [0.2.13] - 2026-08-06

### Added

- Added `deepseek/deepseek-v4-pro` to the OpenRouter model options offered during `opencolab ignite`, listed last in the curated list. OpenRouter runs on the `pi` runtime, which has no reasoning-effort wiring, so no `provider.ts` capability entry was added and the OpenRouter provider default stays `openai/gpt-5.5`. Recorded the new option in the `ignite` curated-model-options requirement in `docs/spec.md`.

## [0.2.12] - 2026-08-05

### Added

- Added `~deepseek/deepseek-v4-flash-latest` (the leading `~` is part of the model id) to the OpenRouter model options offered during `opencolab ignite`, listed last in the curated list as a fast-tier option. OpenRouter runs on the `pi` runtime, which has no reasoning-effort wiring, so no `provider.ts` capability entry was added and the OpenRouter provider default stays `openai/gpt-5.5`. Recorded the new option in the `ignite` curated-model-options requirement in `docs/spec.md`.

## [0.2.11] - 2026-08-03

### Added

- Added `other_usecases/JUBHUNTER_ONBOARDING.md`, a self-contained onboarding prompt for cloning the "Hunter" job-hunter agent on top of OpenColab. It documents the agent's personality and behavior rules, the cross-platform environment setup (base toolchain, LaTeX→PDF for CV compilation, the [`jobcli`](https://github.com/jimezsa/jobcli) search engine, `browser-use` + Chromium, and the jobcli skills), and the step-by-step human onboarding flow (CV → LaTeX blueprint, persona query build, job search with hard-reject + LLM gate, and end-to-end apply). This is documentation only — no code or runtime behavior changes.

### Changed

- Regrouped `opencolab ignite` onboarding so the optional Gemini and Runpod setup no longer sit in the middle of the flow. The core path is now Project → Provider → Telegram, followed by a single "More" step (`configureMore` in `ignite.ts`) that asks one gate — "Set up optional Gemini image generation and Runpod GPU now?" (default No) — and only then runs the existing Gemini built-in tools + pageindex-grounded key setup and the Runpod GPU setup. Declining the gate skips all three at once. No provider/Telegram behavior changed and the individual sub-steps keep their own keep/skip prompts; this only moves the Gemini `GEMINI_API_KEY` step from mid-flow to the end and stacks it with Runpod behind the opt-in. Reordered every scripted answer array in the ignite tests to match the new prompt sequence.
- Workflow live updates now default to ON, and the `/workflow_notifications` toggle is no longer advertised in the Telegram slash-command menu. `createDefaultTelegramConfig` in `project-config.ts` now seeds `notifyWorkflowProgress: true`, and the command was removed from `TELEGRAM_MENU_COMMANDS` in `cli.ts` (so the next `setMyCommands` sync on gateway startup drops it from the menu). The command still works when typed and via `opencolab setup telegram workflow-notifications`, so it remains a live toggle — only the menu entry and the default changed. To carry the new default to existing installs (whose `opencolab.json`, e.g. on the remote host, may already store `notifyWorkflowProgress: false`), bumped the config schema `CURRENT_VERSION` 1 → 2 and added a one-time `migrateTelegram` step that flips the stored flag ON for any config saved before v2; configs already at v2 keep whatever value they hold, so a later opt-out sticks. Updated the persistence/skip tests for the new default and added a `project-config` migration test covering both the pre-v2 flip and the v2 opt-out.

## [0.2.10] - 2026-08-02

### Changed

- Simplified Telegram pairing in `opencolab ignite` to a one-step handshake. After the bot token is set, onboarding now waits for the user to send their bot any message and auto-detects the chat id from that message, then marks the chat paired — the manual "Telegram chat id" and "pairing code" prompts are gone. Added `waitForTelegramHandshake` and `fetchTelegramBotUsername` to `telegram-poller.ts` (drains pending updates first so a stale message can't auto-pair, shows a `t.me/<bot>` link via `getMe`, and acknowledges the chat once paired), a `markTelegramPaired` runtime method, and an optional `waitForTelegramHandshake` ignite dependency. On timeout the flow offers retry, manual chat-id entry (the previous chat-id + pairing-code flow, still available as a fallback), or skip; the `opencolab setup telegram pair start|complete` commands are unchanged. Added handshake tests for the poller and ignite. See `docs/telegram_pair_handshake_spec.md`.
- Refreshed the Anthropic model options offered during `opencolab ignite`. The onboarding model list now leads with `claude-opus-4-8`, keeps `claude-opus-4-7`, drops `claude-opus-4-6`, and replaces `claude-sonnet-4-5` with `claude-sonnet-5`. Added `claude-opus-4-8` and `claude-sonnet-5` to the `anthropic` reasoning-effort capability map in `provider.ts` (both `low|medium|high|xhigh|max`, default `high`) so the new models expose reasoning-effort selection during onboarding. The existing `claude-opus-4-6` and `claude-sonnet-4-5` capability entries and the migration defaults that reference `claude-opus-4-6` are left intact so agents already configured on those models keep their reasoning-effort support and existing configs still upgrade cleanly.
- Expanded the OpenAI and Anthropic model options offered during `opencolab ignite`. Added the OpenAI models `gpt-5.6-sol`, `gpt-5.6-terra`, and `gpt-5.6-luna` (listed ahead of `gpt-5.5`) and the Anthropic model `claude-opus-5` (listed ahead of `claude-opus-4-8`) to the onboarding model list in `ignite.ts`. Added matching entries to the `openai` and `anthropic` reasoning-effort capability maps in `provider.ts` so the new models expose reasoning-effort selection during onboarding: the three `gpt-5.6` models support `low|medium|high|xhigh|max` (default `high`), and `claude-opus-5` mirrors `claude-opus-4-8` with `low|medium|high|xhigh|max` (default `high`). Existing model entries and provider defaults are left unchanged.

### Fixed

- Fixed `spawn ENAMETOOLONG` on Windows from the second message of a session onward. The `claude` and `gemini` runtime defaults passed the entire built prompt (agent context, skills, long-term memory, and the working-memory transcript) as a single command-line argument (`-- {prompt}` / `--prompt {prompt}`). The first message after a restart fit, but once the transcript contained the first exchange the command line crossed the Windows `CreateProcess` limit of 32,767 characters and every subsequent spawn failed before the CLI even started (Linux has a similar ~128 KiB per-argument ceiling, surfacing as `E2BIG`). The default `cliArgs` no longer include a prompt token, so the runner delivers the prompt over stdin — the path the codex runtime already used — which has no size limit. Existing configs with the old prompt-in-argv arg sets (anthropic, minimax, gemini) are migrated to the stdin defaults automatically on load; hand-customized arg sets are left untouched. As a safety net, an `ENAMETOOLONG`/`E2BIG` spawn error now reports a clear message pointing at the `{prompt}` token in `cliArgs` instead of the raw error code. Added migration tests for the retired claude and gemini arg sets and updated the provider default/effort-placement tests.

- Fixed `opencolab ignite` mishandling the "already has a value. Keep it?" confirmation when editing the Telegram bot token (and every other yes/no step). Those confirmations required typing `y`/`n` **and** pressing Enter, while every surrounding onboarding prompt (provider, auth mode, model, reasoning effort) is a single-keypress arrow menu — so users pressed `n` expecting the flow to advance, saw it stall on a seemingly blank line, and pasted the new token. The `n` and the pasted token concatenated into an invalid answer (`n123456:…`), which was rejected with "Please answer 'y' or 'n'." and re-asked the same "Keep it?" question in a confusing loop. Yes/no confirmations now resolve on a single `y`/`n` keypress (Enter still accepts the shown default, Esc still skips the step) via a new `confirmInteractive` prompt, so choosing to edit advances immediately to the token entry and a stray paste can no longer be swallowed into the answer. Added an ignite regression test that edits an existing token through the single-key confirm path and asserts the prompt is asked only once.

## [0.2.9] - 2026-07-07

### Fixed

- Fixed agent-returned files silently dropping when the `@telegram-file` directive wasn't formatted exactly as expected. The Telegram bridge and web-chat parser previously accepted only a single-line directive with an exact `kind` enum, so pretty-printed/multi-line JSON or a mislabeled kind (e.g. `image` instead of `photo`) was discarded without feedback — leading agents to confabulate a "parser isn't wired / routing-layer" excuse because the send failure was never surfaced back to them. The gateway parser now accepts multi-line/pretty-printed JSON after `@telegram-file` and aliases common wrong kinds case-insensitively (`image`/`png`/`jpg` → `photo`, `gif` → `animation`, `pdf`/`doc`/`file` → `document`, `mp3` → `audio`, `mp4` → `video`, …); the web-chat parser mirrors the same multi-line JSON accumulation. Strengthened the `@telegram-file` guidance in the seeded `AGENTS.md` templates (`autoresearch`, `beginner`, `professor`, `specialist`) and the `block-diagram`, `nano-banana`, `pdf-figure-extract`, and `latex-paper-writer` skills (single-line JSON, valid kinds, Windows forward-slash paths, no confabulation), and added tests for multi-line directives and kind aliasing.

### Changed

- Default provider CLI timeout bumped from 30 to 40 minutes (`DEFAULT_PROVIDER_CLI_TIMEOUT_MS` 1800000 → 2400000 ms), still overridable via `OPENCOLAB_PROVIDER_CLI_TIMEOUT_MS`. Updated the config test to match the new default.

## [0.2.8] - 2026-07-04

### Fixed

- Hardened the Windows `.cmd`/`.bat` shim parser so provider CLIs launch on more install layouts. The previous parser stripped `%dp0%` to a relative path with one rigid regex and fell back to `cmd.exe` when it didn't match, which then broke on user paths containing spaces (`"C:\Users\Daniela" no se reconoce como un comando...`). The parser now expands `%dp0%`/`%~dp0` to the shim's real directory, tries every referenced `.js`/`.mjs`/`.cjs` entry, and handles `..` traversal (pnpm), mixed separators, absolute paths, and spaces — resolving to the underlying Node script and spawning it directly with no shell. The `cmd.exe` fallback (used only for unrecognized, non-Node shims) now double-quotes the command and every argument and outer-wraps the line for `cmd /s /c`, so paths with spaces no longer break.

## [0.2.7] - 2026-07-04

### Fixed

- Fixed the Windows CLI launcher added in 0.2.6 still failing with `Could not find the '<cli>' CLI on PATH`. On Windows, npm/pnpm create three files per bin (`claude`, `claude.cmd`, `claude.ps1`); the resolver matched the extension-less `claude` (a Git-Bash shell shim) first and tried to spawn it directly, which Windows cannot execute. The resolver now follows real Windows rules — a bare command name resolves only through `PATHEXT` extensions, never the extension-less file — so it correctly selects `claude.cmd`. Also added fallback lookup directories (npm-global `%APPDATA%\npm`, pnpm `PNPM_HOME`/`%LOCALAPPDATA%\pnpm`, the native installer's `%USERPROFILE%\.local\bin`, and `%ProgramFiles%\nodejs`) so the CLI is still found when the gateway runs as a scheduled task whose `PATH` omits the user's npm directory.

## [0.2.6] - 2026-07-04

### Fixed

- Fixed provider CLIs (`claude`, `codex`, `gemini`, `pi`) failing to launch on Windows when installed via npm/pnpm, which surfaced as a misleading `Anthropic OAuth login required. Run 'claude auth login' and retry. (spawnSync claude ENOENT)` on every Telegram message. npm installs these CLIs as batch shims (`claude.cmd`), which Node cannot spawn by bare name (ENOENT) and refuses to run as a `.cmd` without `shell: true`. A new `src/spawn-cli.ts` launcher resolves the command against PATH/PATHEXT and, for `.cmd`/`.bat` shims, spawns the underlying Node script directly with the current `node` binary — preserving argv exactly (so untrusted, multi-line Telegram prompts cannot be truncated or injected into `cmd.exe`), with an escaped `cmd.exe` fallback for unrecognized shims. Applied to the agent spawn (`provider-agent.ts`) and the OAuth status checks (`secrets.ts`).
- Clarified the OAuth status error: a genuinely missing CLI now reports `Could not find the '<cli>' CLI on PATH...` instead of masquerading as an OAuth login failure.

## [0.2.5] - 2026-07-02

### Fixed

- Fixed stale gateway/runtime state saves clobbering `opencolab.json` changes made by another CLI process. Long-running runtimes now merge their in-memory changes onto the latest disk state before writing, preserving newly-created agents and projects while the gateway is running.

### Added

- Added the shared `browser-use` skill at `projects/SKILLS/browser-use/SKILL.md` for automated browser control via the `browser-use` CLI backed by Playwright Chromium. Covers headed and headless sessions, named persistent sessions, optional `--profile` cookie reuse for authenticated sites, and primitives for open, state, click, input, keys, select, scroll, back, screenshot, extract, and close. The shared `BUILTIN_TOOLS.md` template now advertises `browser-use` under Selected Shared Skills so every agent prompt knows when to reach for real browser navigation (portal logins, ATS/job application walkthroughs, form filling, dashboard clickthroughs, rendered-page screenshots, and JavaScript-only content extraction).
- Added the `frontend-design` shared skill to `skills-lock.json` (sourced from `anthropics/skills`), alongside the existing `shadcn` skill entry, so `opencolab` installs pull in the upstream frontend-design guidance for Studio and other frontend work.
- Added an agent-driven install prompt at `docs/install_prompt/install_prompt.md`. The prompt walks any AI agent (Claude Code, ChatGPT desktop, Cursor, etc.) through an end-to-end OpenColab install: Node 20+ / Claude Code CLI preflight, `npm install -g opencolab`, project + agent creation, Anthropic OAuth wiring for `claude-opus-4-7` with reasoning effort `xhigh`, human-guided BotFather bot creation, chat-id lookup via `@userinfobot`, `opencolab setup telegram` wiring, `pair start` / `pair complete` handshake, `opencolab gateway start --port 4646`, and a final smoke test from Telegram. The prompt is OAuth-only (no `ANTHROPIC_API_KEY`) and explicitly refuses `sudo npm install -g`.

- Added an n8n-style flow diagram for Studio Workflows using `@xyflow/react` + `@dagrejs/dagre`. The Definition tab now renders the workflow as a horizontal block diagram with bezier connections, pan/zoom, controls, and a minimap. Layout is fully deterministic — dagre's compound graph layout positions step nodes inside loop containers via `setParent`, and the loop container is drawn as a dashed amber rectangle around its children with the loop id and bounds shown along the top edge. Agent and decision nodes render the existing `AgentAvatar` (decision adds a small `GitFork` overlay), and human gate / merge / terminate / input use lucide-icon tiles. Edges are color-coded and styled by kind: `sequence` (default solid), `choice` (sky blue, labeled with the choice name), `loop` (amber, animated), `gate` (orange dashed). Active and run-status states still ring the node (running/paused/failed/stopped/complete). The old vertical card-stack diagram (`WorkflowGraph`) is kept in the component tree for reuse but no longer the default render.

### Added

- Added the Studio Workflows visual editor (Phase 3). The Definition tab now exposes a structured metadata + inputs editor that lets the user edit the workflow description and version, and add/rename/remove inputs (each with optional description and a required/optional toggle). The editor sends a JSON patch to a new `PATCH /api/web/projects/:projectId/workflows/:workflowId` endpoint that re-emits canonical XML on the server, validates it, and rejects the change when the workflow has an active run.
- Added an editable XML tab with debounced live validation (500 ms via `POST /workflows/validate`), inline issue list (errors + warnings counted separately), `Save XML` (calls `PUT /workflows/:workflowId/xml`), `Reset`, and `Reload from disk` actions. Save is disabled while the draft has errors; conflicts and validation failures are surfaced both inline and via toast.
- Added a canonical workflow XML serializer (`src/workflows/serializer.ts`) that is the inverse of `parseAndValidateWorkflow` and emits XML for every supported step kind (agent, decision with choices and `onInvalid`, human_gate with `allow=`, merge with optional `separator`, terminate with status + optional message), workflow inputs (with `description` and `optional="true"`), and loops (with `maxIterations`/`maxSteps`/`maxRuntimeMinutes` and nested child steps). Whitespace is normalized; ids, attributes, and references are preserved.
- Added `WorkflowService.applyMetadataPatch(workflowId, patch)` that reads the persisted XML, parses it, applies a `{ description?, version?, inputs? }` patch onto the in-memory definition, re-serializes to canonical XML, validates again before writing, and refuses while an active run exists. Surfaced through `OpenColabRuntime.patchWorkflowMetadata` and the new web endpoint.
- Added shared `WebWorkflowMetadataPatchRequest`/`WebWorkflowInputPatch` DTOs and a typed `api.patchWorkflowMetadata(projectId, workflowId, payload)` client helper.
- Added three new tests covering the serializer round-trip across all built-in templates (`blank`, `review-loop`, `judge-and-retry`), an end-to-end `patchWorkflowMetadata` that updates description/version/inputs and verifies the persisted XML + parsed detail, and a negative test rejecting invalid input names (`1bad` fails the `^[a-zA-Z][a-zA-Z0-9_-]{0,63}$` rule).

### Added (Phase 1 + Phase 2 + Phase 4)

- Added the OpenColab Studio Workflows page at `/projects/:projectId/workflows`, replacing the placeholder route with a list-first layout. The left pane lists every workflow in the active project (id, version, step count, declared inputs, last update). Selecting a workflow loads its diagram, run history, and source XML; the selection is deep-linkable through `?workflow=<id>&run=<runId>` query parameters.
- Added a generated workflow diagram that consumes a normalized `WebWorkflowGraph` DTO (nodes, edges, loops, validation issues) derived from the same parser/validator the runtime uses. Agent and decision nodes reuse the existing `AgentAvatar` (provider-specific logo); non-agent steps render with lucide icons (`BotIcon`, `GitForkIcon`, `HandIcon`, `MergeIcon`, `StopCircleIcon`, `LogInIcon`). Loops are rendered as dashed containers showing `maxIterations`/`maxSteps`/`maxRuntimeMinutes`; sequence/choice/loop/gate edges are labeled only when meaningful (decision branch names, loop-back arrows, human gates).
- Added a workflow inspector with `Definition`, `Runs`, and `XML` tabs. The Definition tab shows declared inputs and the diagram. The Runs tab lists runs with a status badge and click-to-select, then opens the run inspector below. The XML tab streams the persisted `workflow.xml` plus its path and last-modified time.
- Added a `Start run` dialog (right-side sheet) that collects required inputs declared by the workflow, validates that required fields are non-empty, calls `api.startWorkflow`, and auto-selects the new `runId` in the runs tab.
- Added run controls (Pause, Resume, Stop, Refresh) in the run inspector, enabled per current status (Pause only when running/queued; Resume only when paused without a pending human gate; Stop while not terminal). Each control hits the typed client helper and refreshes durable state after the action.
- Added a human-gate approval form that renders only when a run has a `pendingGate`. It shows the gate prompt and only the actions the gate allows (`approve`/`retry`/`stop`/`edit`/`branch`); `edit` parses `key=value` lines into approval `values`, and `branch` requires a target step id. Submits via `api.approveWorkflowRun`.
- Added SSE-backed live updates in the run inspector. The panel subscribes to `/workflow-runs/:runId/events` and re-renders status badges (phase, step, iteration), step history, and the events list as messages arrive; whenever the streamed status flips to `paused` or a terminal kind, the panel refetches the full run detail so `pendingGate` and `stepHistory` stay accurate without a manual reload.
- Added new web endpoints under `/api/web/projects/:projectId/workflows` and `/api/web/projects/:projectId/workflow-runs`: `GET /workflows/templates` (lists `blank`, `review-loop`, `judge-and-retry`), `POST /workflows` (`{ workflowId, template }` or `{ workflowId, xml }`, validates before writing), `GET /workflows/:workflowId/xml`, `PUT /workflows/:workflowId/xml` (validates the draft, rejects id mismatch between URL and `<workflow id="...">`, blocks while the workflow has an active run), `POST /workflows/:workflowId/duplicate` (`{ workflowId }`), `POST /workflows/validate` (free draft), `POST /workflows/:workflowId/validate` (persisted), `GET /workflows/:workflowId/graph` (normalized `WebWorkflowGraph`), `DELETE /workflows/:workflowId` (default 409 when run history exists; opt-in `cascade=true` with optional workflow-id confirmation removes the workflow and its runs), and `POST /workflow-runs/:runId/pause` (cooperative pause).
- Added a cooperative pause primitive on the workflow runner and registry. `markPauseRequested(runId)` records a request without aborting the active provider call; the runner checks the predicate between steps and transitions the run to `paused` at the next safe boundary (after any active agent step finishes), writing durable state and emitting a new `run_paused` event. Resuming clears the pause flag via `clearPauseRequested(runId)`. New `WorkflowEventKind` values: `pause_requested` and `run_paused`.
- Added `WorkflowService` methods to back the new endpoints: `listTemplates`, `getTemplateXml`, `readXml`, `updateXml` (validation + id-mismatch + 256 KB cap + active-run guard), `validateXml`, `duplicateWorkflow`, `deleteWorkflow` (with `cascade` option and `workflow_has_runs` error code), `getGraph`, and `pauseRun`. Exposed through `OpenColabRuntime` as `listWorkflowTemplates`, `readWorkflowXml`, `updateWorkflowXml`, `validateWorkflowXml`, `duplicateWorkflow`, `deleteWorkflow`, `getWorkflowGraph`, and `pauseWorkflowRun`.
- Added shared DTOs in `src/web/shared/types.ts`: `WebWorkflowGraph`, `WebWorkflowGraphNode`, `WebWorkflowGraphEdge`, `WebWorkflowGraphLoop`, `WebWorkflowGraphAgent`, `WebWorkflowValidationIssue`, `WebWorkflowValidationResponse`, `WebWorkflowTemplate`, `WebWorkflowTemplateId`, `WebWorkflowCreateRequest`/`Response`, `WebWorkflowXmlResponse`, `WebWorkflowUpdateXmlRequest`, `WebWorkflowDuplicateRequest`, `WebWorkflowDeleteRequest`/`Response`, `WebWorkflowValidateRequest`, and `WebWorkflowPauseResponse`.
- Added typed client helpers in `src/web/client/src/lib/api.ts`: `workflows`, `workflow`, `workflowGraph`, `workflowXml`, `workflowTemplates`, `createWorkflow`, `updateWorkflowXml`, `duplicateWorkflow`, `deleteWorkflow`, `validateWorkflowXml`, `workflowRuns`, `workflowRun`, `workflowRunStatus`, `startWorkflow`, `pauseWorkflowRun`, `stopWorkflowRun`, `resumeWorkflowRun`, `approveWorkflowRun`, and `workflowRunEventsUrl`. The client now also generalizes JSON helpers into `postJson`/`putJson`/`deleteJson` over a shared `sendJson` core.
- Added eight new workflow tests under `tests/workflows.test.ts` covering: `readWorkflowXml` round-trip, `updateWorkflowXml` id-mismatch + missing-workflow rejection, `validateWorkflowXml` parser errors and good drafts, `duplicateWorkflow` id rewrite and refusal of existing targets, `deleteWorkflow` run-history guard plus `cascade` removal, `getWorkflowGraph` node/edge/loop/validation shape, `listWorkflowTemplates` descriptors, and `pauseWorkflowRun` cooperative pause-between-steps with resume-completes-second-step.

## [0.2.4] - 2026-05-28

### Added

- Added project-scoped multi-agent workflows as a first-class runtime contract (phases 1-6 of `docs/workflows.md`). Workflow definitions live at `projects/<project_id>/workflows/<workflow_id>/workflow.xml`, runs persist to `projects/<project_id>/workflows/<workflow_id>/runs/<run_id>/` with `RUN.md` (YAML frontmatter for `workflow_id`, `run_id`, `project_id`, `status`, `created`, `updated`, `initiator`, `current_step`, `iteration`), `state.json` (durable execution state), `status.json` (latest durable status snapshot for CLI/web readers), append-only `events.jsonl`, `inputs/initial.md`, and `steps/<step_id>/` directories holding `input.md`, `output.md`, `decision.xml`, and `meta.json` per step iteration.
- Added a safe in-house XML parser (`src/workflows/xml.ts`) that explicitly rejects `<!DOCTYPE>` and `<!ENTITY>` declarations and processing instructions, enforces a 256 KB input cap and 64-level nesting cap, supports `<![CDATA[...]]>` sections plus the standard `&amp;`/`&lt;`/`&gt;`/`&quot;`/`&apos;`/numeric character entities, and reports errors with line numbers via `XmlSyntaxError`.
- Added a normalizing workflow parser/validator (`src/workflows/parser.ts`) that turns workflow XML into a strict in-memory `WorkflowDefinition`, validates workflow/step/loop/input/output ids against `^[a-zA-Z][a-zA-Z0-9_-]{0,63}$`, rejects duplicate step ids, unknown decision-branch targets, unsupported child elements, and unbounded loops (every `<loop>` must declare at least one of `maxIterations`, `maxSteps`, or `maxRuntimeMinutes`), and emits warning-severity issues for prompt template references to unknown values without aborting validation.
- Added five supported step types: `agent` (one project agent with a generated `<prompt>` and optional `<output name="..." />`), `decision` (one project agent that must end with a strict `<workflow-decision action="continue|stop|branch|needs_human|fail" next="..." reason="..." />` line, with `<choices>` enumerating named `<choice next|terminate|gate>` targets and an `onInvalid="pause|fail"` policy), `human_gate` (pauses the run with a configurable `allow="approve,stop,retry,edit,branch"` set), `merge` (concatenates declared `<input name="..." />` values into a single named `<output>` with a configurable `separator`), and `terminate` (ends the run with `status="success|failed|stopped"` and an optional `<message>`).
- Added template variable expansion in `<prompt>` text: `${input.<name>}` resolves against workflow inputs, `${<output_name>}` resolves against any prior step's named output, and `${<step_id>.output}` resolves against the most recent raw output of a specific step. Unknown variables are left in place and surfaced as validation warnings.
- Added a sequential `WorkflowRunner` (`src/workflows/runner.ts`) that drives one workflow run at a time, increments per-loop iteration counters on each entry to a loop's start step, enforces `maxIterations`/`maxSteps`/`maxRuntimeMinutes` before each step, persists `state.json`/`status.json`/`events.jsonl`/`RUN.md` on every transition, writes per-step `input.md`/`output.md`/`decision.xml`/`meta.json`, calls project agents through the same `ProviderAgent.respondFor` path used by Telegram and Studio chat (with a fresh empty memory context so workflow steps do not pollute the active human chat session), enforces cooperative cancellation through `AbortController` and `state.stopRequested`, parses decision agent output, and routes invalid decision blocks to a pause or fail per the step's `onInvalid` policy.
- Added an in-process active workflow run registry (`src/workflows/registry.ts`) that tracks per-run `AbortController`, latest `WorkflowRunStatus` snapshot, a bounded backlog (200 entries) of recent `WorkflowEvent`s, and three listener sets (status, event, progress) for live SSE/CLI subscribers. The registry is a live coordination layer; durable truth stays in the run folder, especially `state.json`, `status.json`, and `events.jsonl`.
- Added a transport-neutral `WorkflowService` (`src/workflows/service.ts`) that wraps the parser, runner, registry, and storage so CLI, runtime, and web layers share one execution path. It exposes `listWorkflows`, `validateWorkflow`, `getWorkflowDetail`, `createWorkflow`, `startRun`, `stopRun`, `resumeRun`, `approveRun`, `getRunState`, `getRunStatus`, `resolveRun`, `listRunSummaries`, and `listRunEvents`, plus three built-in templates (`blank`, `review-loop`, `judge-and-retry`).
- Added workflow methods on `OpenColabRuntime`: `listWorkflows`, `getWorkflowDetail`, `validateWorkflow`, `createWorkflow`, `startWorkflowRun`, `stopWorkflowRun`, `resumeWorkflowRun`, `approveWorkflowGate`, `getWorkflowRun`, `getWorkflowRunStatus`, `resolveWorkflowRun`, `listWorkflowRuns`, and `listWorkflowRunEvents`. A per-project `WorkflowService` instance is cached on the runtime so the CLI and the Studio web server share the same in-process registry and abort controllers.
- Added the `opencolab workflow` CLI command group with subcommands `list`, `show --workflow-id <id>`, `validate --workflow-id <id>`, `create --workflow-id <id> [--from blank|review-loop|judge-and-retry]`, `run --workflow-id <id> [--input <text>|--input-file <path>|--input-json <json>] [--wait true|false]`, `status --run-id <id>`, `logs --run-id <id> [--follow]`, `stop --run-id <id>`, `resume --run-id <id>`, `approve --run-id <id> --decision continue|stop|retry|branch:<step>|edit [--values-json <json>]`, and `runs [--workflow-id <id>]`. `--input <text>` is shorthand for `{ "task": "<text>" }`, `--wait true` blocks the CLI until the run reaches a terminal or paused state and streams events as they happen, and `--follow` tails `events.jsonl` until completion.
- Added Studio web routes under `/api/web/projects/:projectId/workflows` and `/api/web/projects/:projectId/workflow-runs`: `GET /workflows`, `GET /workflows/:workflowId`, `POST /workflows/:workflowId/runs`, `GET /workflow-runs/:runId`, `GET /workflow-runs/:runId/status`, `GET /workflow-runs/:runId/events` (Server-Sent Events with a `history` replay of `events.jsonl` followed by live `progress` and `status` events, plus periodic keep-alive comments), `POST /workflow-runs/:runId/stop`, `POST /workflow-runs/:runId/resume`, and `POST /workflow-runs/:runId/approve`. The Studio web request handler now allows non-GET methods on the workflow namespaces while the rest of the read-only DTO API continues to reject non-GET methods with `405`.
- Added shared workflow DTOs in `src/web/shared/types.ts` (`WebWorkflowSummary`, `WebWorkflowDetail`, `WebWorkflowStepSummary`, `WebWorkflowLoopSummary`, `WebWorkflowInput`, `WebWorkflowRunSummary`, `WebWorkflowRunDetail`, `WebWorkflowRunStatusDto`, `WebWorkflowPendingGate`, `WebWorkflowRunProgress`, `WebWorkflowEvent`, `WebWorkflowStartRequest`, `WebWorkflowStartResponse`, `WebWorkflowStopResponse`, `WebWorkflowApprovalRequest`, `WebWorkflowStepKind`, `WebWorkflowRunStatus`, `WebWorkflowRunPhase`) so the browser never reads raw `state.json`, `status.json`, or `events.jsonl` directly.
- Added a durable `WorkflowRunStatus` model with `currentStepId`, `currentStepType`, `currentAgentId`, `currentAgentLabel`, `currentPhase` (`validating`, `preparing_input`, `running_agent`, `parsing_decision`, `waiting_for_human`, `writing_outputs`, `choosing_next_step`, `completed`), `iteration`, `maxIterations`, `progress.current`/`progress.total`, `pendingGate`, and `error`, written to `status.json` on every transition so Studio and CLI status readers can answer "which workflow is running, which step is active, which agent is currently working, what phase that agent is in, which loop iteration is active, whether the run is waiting for a human, whether the run can be stopped/resumed/approved" even after the gateway restarts.
- Added the shared `workflow-builder` skill at `projects/SKILLS/workflow-builder/SKILL.md`. The skill teaches agents how to design bounded workflow XML, choose project agents for each role, use the five step types, write strict decision prompts, validate workflows before running them, and operate runs through the `opencolab workflow ...` CLI. It explicitly states that it authors and operates workflows through the CLI and is not the workflow engine.
- Added workflow runtime tests under `tests/workflows.test.ts` covering XML rejection of DOCTYPE declarations, CDATA/entity handling, loop-bounds validation, duplicate step ids and unknown branch targets, acceptance of the `review-loop` template, workflow creation and listing, error surfacing in `validateWorkflow`, end-to-end execution of a single-agent workflow with a mocked agent responder, decision-step parse-error pause + retry via human gate, and stop-mid-flight cancellation that aborts the active agent call and transitions the run to `stopped`.

### Changed

- `README.md` "Project and Agent Commands" now lists `opencolab workflow list|create|run|status` alongside the existing project, agent, and gpu commands, and the "Features first release" / "Next feature direction" sections now mark the workflow runtime as shipped with a pointer to `docs/workflows.md`.
- `AGENTS.md` "Core implementation areas" now documents `src/workflows/` as the workflow parser/validator/runner/registry/service module, and the seeded shared-skill rules now mention `workflow-builder` as the canonical authoring/operating path for project workflows.
- `docs/workflows.md` header now states that phases 1-6 are implemented and points at the matching `src/workflows/`, CLI command group, runtime API, web routes, and `workflow-builder` skill, while phase 7 (parallel branches, subworkflow calls, artifact-aware routing, per-project templates, visual Studio editing) is still listed as future work.

## [0.2.3] - 2026-05-26

### Added

- Added OpenColab Studio chat, a first-class local web chat interface at `/projects/:projectId/chat` for talking to any project agent from the Studio browser. The route is reachable from the project sidebar, project detail, agent detail, and conversation list rows, and supports `?agent=<agentId>`, `?session=<sessionId>`, and `?artifact=<artifactId>` deep links, defaulting to the project's active agent when no `agent` query is present.
- Studio chat ships a three-region desktop layout (left agent/session rail, center transcript + composer, right live-status / returned-files / preview rail), with chat-as-primary-surface mobile fallbacks. The transcript renders user and assistant turns chronologically, attaches upload chips to user turns and returned-file chips to assistant turns, and pins the composer to the bottom.
- The composer supports multi-line text, file attach with chip list and per-chip remove, send, stop, an empty-or-no-agent disabled state, and keyboard behavior (`Enter` to send, `Shift+Enter` for newline, `Escape` to clear the local draft when no upload is pending).
- The agent picker lists every agent in the active project, shows the active provider/model in compact form, surfaces an `active` badge for the project's active agent and a `busy` badge when a Telegram or web turn is already running for that agent, disables sending to a busy agent unless the active turn belongs to the open session, and persists the selected agent in the URL query string.
- Live status follows the Telegram semantics without copying the Telegram API behavior: it consumes normalized `TaskProgressEvent` objects, renders a bounded recent meaningful activity list (up to six lines) with the newest visible line marked `🟢` and older visible lines marked `⚪`, surfaces warnings and `needs_input` events through `aria-live` and styling, lets the user stop a running turn, keeps the last summary visible after completion until the user selects a file or sends another message, and never appends progress events to `memory/Session/` conversation memory.
- Added shared chat/Markdown rendering through `components/markdown/markdown-message.tsx`, which uses `react-markdown` + `remark-gfm` + `remark-math` + `rehype-katex` + `rehype-highlight` so chat messages, returned Markdown files, and previews all render GitHub-flavored Markdown, fenced code blocks with highlighting, tables, inline `$...$` math, and display `$$...$$` math while leaving dollar signs inside fenced code blocks alone.
- Added a generic, reusable `components/pdf/pdf-viewer.tsx` that wraps `react-pdf` + `pdfjs-dist` with page navigation, page count, zoom, an "open raw" affordance, and the 50 MB inline guard; the existing research PDF viewer and the new chat artifact rail both delegate to it instead of duplicating the worker setup.
- Added previews in the chat right rail for returned PDFs (inline via the generic viewer), Markdown (math-capable renderer with directory-aware relative link resolution), plain text (scrollable monospace block), and images (fit-to-pane). Unknown or unsafe types render metadata plus "open raw" and "download" actions instead of executing arbitrary HTML.
- Added new `/api/web/projects/:projectId/chat/*` HTTP routes on the gateway: `GET /agents`, `GET /sessions`, `GET /sessions/:sessionId`, `POST /sessions/new`, `POST /sessions/:sessionId/reset`, `POST /uploads`, `POST /send`, `POST /turns/:turnId/stop`, `GET /turns/:turnId`, `GET /turns/:turnId/events` (Server-Sent Events), and `GET /files/:fileId`. Send returns `{ turnId, sessionId, status }` and 409s with the active turn summary when the agent is busy; the SSE stream emits `progress`, `message`, `completed`, and `error` events with periodic keep-alive comments.
- Added a sibling web turn registry owned by the new `src/web/server/chat.ts` module (instead of pretending the browser is a Telegram chat), which tracks the per-process turn state, abort controllers, SSE subscribers, progress history (bounded to fifty events), and a server-side file registry with opaque randomly-generated upload/returned-file IDs.
- Added `OpenColabRuntime.runWebChatTurn` plus `resolveProjectAgentPair`, `isAgentBusyOnGateway`, `webChatActiveSessionId`, `webChatListSessionIds`, `webChatReadSessionMessages`, `webChatActivateSession`, `webChatResetSession`, and `webChatAppend` so the chat module can share `ProviderAgent`, prompt memory, and `memory/Session/` with the Telegram gateway without coupling to Telegram-specific inbound parsing.
- Added `ConversationStore.getActiveSessionId`, `listSessionIds`, `activateSession`, and `readSessionMessages` so the chat module can target a specific session, switch the active session marker safely, and replay an entire session's transcript instead of just the current-day window.
- Added project-scoped upload storage at `projects/<project_id>/AGENTS/<agent_id>/uploads/<YYYY-MM-DD>/<upload_id>/<safe_filename>`, with ASCII-normalized safe filenames (path-separator and dotfile stripped), preserved original filename plus size, MIME type, and kind in a per-batch `manifest.json`, rejection of path traversal and symlink escapes, a configurable per-file size cap (100 MB) and total-request cap (250 MB), and synthetic `TelegramFilePayload` entries that surface uploaded local paths in the `[telegram_files]` block fed to the provider prompt.
- Added returned-file directive parsing that reuses the existing `@telegram-file <json>` concept but maps each directive into a typed `WebChatAttachment` record, resolves relative references against the agent directory, accepts absolute paths and `file://` URLs only when they resolve inside the active agent directory (with symlink-escape detection through `realpath`), strips the directive lines from rendered assistant prose, and preserves the raw directives in `memory/Session/` so the agent still sees its own previously-returned files on the next turn.
- Added a project-scoped file streaming endpoint with content type, size, `ETag`, `If-None-Match` 304 handling, HTTP `Range` support, conservative inline-vs-attachment `Content-Disposition` (inline only for PDF/Markdown/image/text), and a hard refusal to serve files outside the resolved allowed root.
- Added a minimal in-process multipart parser used by the upload endpoint (no third-party dep) plus an `ApiError` class on the client that carries the response status and body so the chat composer can render a busy-agent message inline when a `409` comes back.
- Added the shared `WebChat*` DTOs in `src/web/shared/types.ts` (`WebChatAgentOption`, `WebChatAttachment`, `WebChatAttachmentKind`, `WebChatMessage`, `WebChatProgressEvent`, `WebChatProgressKind`, `WebChatSessionDetail`, `WebChatSessionSummary`, `WebChatTurn`, `WebChatTurnStatus`, `WebChatSendRequest`, `WebChatSendResponse`, `WebChatUploadResponse`, `WebChatNewSessionResponse`) so the browser never reads raw `opencolab.json`, raw JSONL session files, or provider logs directly.
- Added a new `components/ui/textarea.tsx` (shadcn-style) for the composer, and wired the chat route into the sidebar navigation and top-bar route descriptor.
- Added eight backend tests under `tests/web-chat.test.ts` covering attachment-kind detection, safe-filename normalization, allowed-root containment with symlink escapes, `@telegram-file` directive stripping with unsafe-path drops, the `[telegram_files]` inbound block formatter, the multipart parser, the new conversation-store/runtime session helpers, and the boundary where `runWebChatTurn` appends only the user turn and leaves assistant persistence to the chat module.
- Studio chat now renders image attachments inline inside the chat turn through a shared `AttachmentsRow` helper: image-kind files appear as full-width, lazy-loaded thumbnails (`w-full max-h-[28rem]` with `object-contain` so aspect ratio is preserved) that open in a click-anywhere/Escape-to-close lightbox dialog (React portal, `fixed inset-0 z-50 bg-black/85`, image capped at 92vw/92vh with a top-right close button), while non-image attachments group below the images and keep using the existing chip layout. Works the same for user uploads (inside the orange `you` bubble) and agent-returned files (under the assistant Markdown).
- Studio chat transcript gained a top-center "View full session" pill button (lucide `ArrowUpToLineIcon`, secondary variant, rounded full) that smooth-scrolls back to the start of the session. The composer + inline live-status panel now react to scroll _direction_ — they collapse out of the layout (`hidden`, `aria-hidden`) when the user is scrolling upward through history, freeing that area for the `MessagesList` viewport, and reappear as soon as the user starts scrolling back down or reaches the bottom. Auto-scroll on new messages is gated by a separate near-bottom flag so a streaming reply never yanks the user away from history.
- Studio chat now exposes project research directly from the chat surface through a new shadcn-style `Accordion` (Radix-backed) in the left rail. The rail has two collapsible sections — `Returned files` (chat attachments, open by default, count badge) and `Research` (open by default, project research runs from `/api/web/projects/:id/research`). Each research run is a nested accordion item whose header shows the topic, skill, status, and corpus icons (papers / summaries / diagrams) reused from the existing research card; expanding a run lazy-loads its file tree, filters to previewable kinds (`pdf`, `markdown`, `image-*`, `json`, `text`), and sorts entries by kind priority (`pdf` → `markdown` → `image` → `text` → `archive`/`audio`/`video`/`other`) then by name. Each file row uses a kind-specific lucide icon — `BookOpen` for PDFs, `FileText` for Markdown / text, `Braces` for `.json`, `Image` for diagrams — and the rail's three list bodies (returned files, research run list, per-run file list) are wrapped in bounded `overflow-y-auto` containers so long sections scroll inside the accordion. A `researchFileToAttachment(projectId, runId, file)` helper normalizes `WebResearchFile` entries into `WebChatAttachment` shape so the shared `AttachmentPreview` can preview research outputs unchanged.
- Studio chat now has a dedicated right-side preview panel that is always visible at the same `w-72` width as the left rail (keeping the chat horizontally centered between the two side rails). The panel shows a small `Preview` label and an empty-state hint when nothing is selected, or the selected file's name plus a close button and the shared `AttachmentPreview` (PDF, Markdown, image, text) when a file is picked from either the `Returned files` or the `Research` section of the left rail.

### Changed

- Routed Codex defaults now include `--skip-git-repo-check` so OpenColab-managed Codex runs can start in non-git workspaces.
- Default provider models bumped: Anthropic now defaults to `claude-opus-4-7`, OpenAI now defaults to `gpt-5.5`, and Gemini now defaults to `gemini-3.5-flash`. Existing configured agents keep their saved model.
- The research PDF viewer is now a thin adapter over the generic `components/pdf/pdf-viewer.tsx`, so the chat artifact rail can preview returned PDFs without duplicating the `react-pdf` worker setup.
- The Studio web request handler now allows any HTTP method for the `/api/web/projects/:projectId/chat/*` namespace (previously the whole `/api/web/` surface was GET-only), while the rest of the read-only DTO API continues to reject non-GET methods with `405`.
- The Studio client bundle now imports `katex/dist/katex.min.css` at the app entry so math rendering works in chat messages, returned Markdown previews, and any future Markdown viewer that opts into the shared component.
- Added `katex`, `remark-math`, and `rehype-katex` as Studio client dependencies in `src/web/client/package.json`.
- Studio chat transcript styling now drops the bordered message bubble for assistant turns so the agent's Markdown response spans the full transcript width without any framing. User turns render as a right-aligned, rounded (`rounded-2xl`) light-orange bubble (`bg-orange-100`, dark-mode tinted `bg-orange-500/15`) capped at 85% width with a small grey `you` label on top; assistant turns no longer carry a label. The "thinking…" pending indicator was removed entirely.
- The Studio chat agent picker and session list have moved out of the chat route's left column into a new "Chat" sidebar group. A `ChatSidebarHost` context wraps the AppShell tree so the chat route registers its agents, sessions, selection callbacks, and loading flags through `useRegisterChatSidebar`, and the sidebar reads them via `useChatSidebarValue`. The chat route now renders a 2-column layout (transcript + right rail) wrapped in a `flex justify-center` row with an inner `max-w-6xl w-full` grid, so the conversation stays horizontally centered inside `SidebarInset` regardless of whether the sidebar is expanded or collapsed to icons.
- Studio chat live status has moved out of the right rail and now renders inline above the composer, inside the chat interface itself. `LiveStatus` lost its `h-full` flex sizing for a natural-height layout with a bounded `max-h-36` `aria-live` scroll area, and the SSE completion handler no longer clobbers a terminal status with `null` — so the last summary (with `completed`/`failed`/`stopped`/`timed_out` badge and elapsed time) stays visible until the user sends another message or switches sessions. The right rail now always shows returned files.
- Installed `@tailwindcss/typography` and enabled it via `@plugin "@tailwindcss/typography";` in `src/web/client/src/index.css`, so the `prose prose-sm` classes on chat messages and returned Markdown previews actually produce paragraph, list, table, code block, and blockquote spacing instead of rendering Markdown content as a single compact run of text.
- Studio chat now blends into the page background: the central transcript `<section>` no longer draws a border, the inner `ScrollArea` inside the right-rail file list drops its border, and the composer's inner `Textarea` no longer renders its own border, focus ring, shadow, or input background, so the text field sits flush inside the rounded composer container.
- Studio chat composer was redesigned as a single vertically centered flex row (`items-center`): icon-only Attach button on the left (`size="icon"` ghost button, `aria-label`/`title` preserved), the textarea in the middle (`flex-1 min-h-0 max-h-48 resize-none` with `field-sizing-content` so it starts at one row and grows), and an icon-only Send / Stop button on the right. The labeled `Attach`/`Send`/`Stop` text was dropped; the buttons share a vertical centerline with the textarea so they stay centered as the prompt grows, and the wrapper + textarea both keep symmetric `p-2` / `py-2` vertical padding.
- Studio chat layout was restructured around a three-column flex row inside `SidebarInset`: the `Returned files` rail is docked on the left at `w-72`, the chat `<section>` sits in a `flex-1 justify-center` middle column capped at `max-w-3xl`, and the right preview rail mirrors the left at `w-72`. The whole row keeps the chat horizontally centered both when the sidebar is expanded and when it collapses to icons, and a `lg:` breakpoint hides the side rails on narrow viewports.
- The Studio sidebar now defaults to closed (`defaultOpen={false}` on `SidebarProvider`) and uses `collapsible="offcanvas"` so the closed state slides the rail fully out of view (no icon strip remains). A new `SidebarHoverGuard` mounted inside the `SidebarProvider` watches `mousemove` on non-mobile viewports and opens the sidebar (`setOpen(true)`) when the pointer reaches the very left edge (`clientX <= 12px`) and closes it (`setOpen(false)`) once the pointer moves past the sidebar's open width (`clientX > 320px`), so the sidebar peeks in on hover and disappears as soon as the pointer leaves the left side.
- Studio chat right-side preview panel widened from `w-72` to responsive `w-96 xl:w-md 2xl:w-lg` so research PDFs render at a usable size in the rail. The generic `components/pdf/pdf-viewer.tsx` now sizes each page to its container width via a `ResizeObserver` (zoom multiplies the container width instead of a fixed scale) and exposes a fullscreen toggle (lucide `Maximize2`/`Minimize` icon button) that overlays the viewer with `position: fixed inset-0 z-50` for full-viewport reading; `Escape` exits fullscreen, and the existing "Open" raw-tab link is retained.

### Removed

- Removed the Studio Conversations page (`/projects/:projectId/conversations`), its sidebar entry, the project-detail "Conversations" tab, the matching `GET /api/web/projects/:projectId/conversations` and `GET /api/web/projects/:projectId/conversations/:sessionId` HTTP routes, the `api.conversations` / `api.conversation` client helpers, and the now-dead `getConversationDetail` / `isActiveSession` / `toWebMessage` server helpers. The new chat route supersedes the dedicated conversations browser; the `listProjectConversations` / `listAgentConversations` DTO builders stay because the dashboard, agent detail "recent sessions", and chat session list still consume them.
- Removed the Studio Artifacts page (`/projects/:projectId/artifacts`), its sidebar entry, the project-detail "Artifacts" tab, the matching `GET /api/web/projects/:projectId/artifacts` HTTP route, and the `api.artifacts` / `WebArtifactSummary` client import. The `listProjectArtifacts` server helper and `WebArtifactSummary` DTO stay because the dashboard and project overview still surface `recentArtifacts` and `artifactCount` summaries.
- Removed the Studio Research page (`/projects/:projectId/research`, `/projects/:projectId/research/:runId`, `/projects/:projectId/agents/:agentId/research`), its sidebar entry, the agent-detail "Research" tab and `AgentResearchTab` helper, the `api.agentResearch` client helper, and the entire `components/research/` folder (`file-tree`, `markdown-viewer`, the research PDF adapter, and `research-list`). The chat file rail's `Research` accordion now hosts project research instead, so `api.research`, `api.researchRun`, `researchFileUrl`, and the matching server handlers stay in place.
- Dropped the "Overview" entry (and its unused `Badge` import) from the Active Project sidebar group; the project overview is still reachable by clicking a project card on `/projects`.

### Fixed

- OpenColab Studio research browser PDF viewer no longer fails with an API/Worker version mismatch; `pdfjs-dist` is now pinned to the exact version `react-pdf` bundles so the worker and the API agree.
- Studio chat side rails (`Returned files` + `Research` accordion on the left, file preview on the right) no longer scroll out of view when the user scrolls up through the transcript. `SidebarInset` is now pinned to exactly the viewport height (`h-svh overflow-hidden`), the `AppShell` outlet wrapper carries its own `min-h-0 overflow-auto` so non-chat routes keep their natural page-level scroll, and the chat route's outer flex row now sets `overflow-hidden` so only the `MessagesList` viewport scrolls — the accordion, the preview rail, and the composer stay pinned in place.

## [0.2.2] - 2026-05-16

### Fixed

- Windows background gateway Task Scheduler XML is now written as UTF-16LE with a BOM, fixing `schtasks` startup failures that reported malformed XML or an encoding switch error.

## [0.2.1] - 2026-05-16

### Fixed

- Windows background gateway tasks now run through a hidden supervisor script that restarts the foreground gateway after any exit, with Task Scheduler restart-on-failure kept as an outer safety net.

### Changed

- Seeded role `AGENTS.md` templates are now shorter and defer reusable maintenance, memory, tool, and runtime-surface rules to the shared agent files and injected built-in guidance.
- Shared `ALMA.md` guidance now carries common evidence-discipline rules for separating facts, assumptions, and open questions, citing non-obvious claims, stating uncertainty, and avoiding invented sources, data, results, or tool outputs.
- The bootstrap template no longer suggests example agent names during first-run identity setup.

## [0.2.0] - 2026-05-08

### Added

- Seeded `PROJECT-AND-TEAM.md` now includes front matter for a short project name, short description, and project emoji, and professor guidance now tells the lead agent to fill those fields once project identity is known.

### Changed

- OpenColab Studio now renders the projects list as a card grid with NotebookLM-style cards sourced from each project's `PROJECT-AND-TEAM.md` front matter (`project_name`, `project_description`, `project_emoji`), pastel tint hashed by project id, large emoji, 2-line clamped title, and a footer with relative activity time and agent count.
- OpenColab Studio agent cards now share the project card layout — pastel tint hashed by agent id, larger provider avatar top-left, active badge, 2-line clamped agent id, and a provider/model footer with a heart-icon heartbeat status line that shows the time-until-wake from `HEARTBEAT.md` `after:` or `idle` when none is scheduled — and both grids use the same responsive breakpoints and inset horizontal padding.
- The OpenColab Studio dashboard stat cards (active project, projects, agents, gateway) and the project detail Agents tab now share the same pastel-tinted, ring-less card style and inset horizontal padding as the projects and agents grids; the agent card markup is now a single shared component reused by the agents roster and project detail.
- The web interface spec was updated to require card grids for both projects and agents while keeping tables for artifacts and runs.

## [0.1.11] - 2026-05-04

### Fixed

- Telegram file return directives now upload local `file://` URLs and Windows absolute paths as multipart files while keeping remote URLs as Bot API references.
- Windows background gateway startup no longer opens an extra closeable Command Prompt window; Task Scheduler now launches the gateway through a hidden noninteractive PowerShell wrapper.

## [0.1.10] - 2026-05-04

### Fixed

- Windows `opencolab gateway start` now supports background mode through a per-user Task Scheduler task instead of failing with the macOS/Linux-only service error.
- Manual SSH live session state writes are now atomic, avoiding intermittent `Unknown manual SSH session` reads while the detached worker updates `session.json`.

## [0.1.9] - 2026-05-03

### Added

- Added OpenColab Studio, a local web interface served by the existing gateway that exposes a sidebar-driven dashboard for active project/agent, projects, agents, conversations, artifacts, GPU runs, and gateway/provider health.
- Added a Vite + React + Tailwind v4 + shadcn/ui client under `src/web/client/`, read-only `/api/web/*` DTO handlers under `src/web/server/`, and shared DTOs under `src/web/shared/types.ts`.
- Added `pnpm run web:dev` and `pnpm run web:build` scripts; `pnpm run build` now builds and copies the static client bundle into `dist/web/`, and the published package now ships `dist/web` alongside `dist/src`.
- Added the shared `latex-paper-writer` skill for creating, editing, Git-versioning, compiling, and returning scientific LaTeX papers, reports, and research-derived PDF summaries with venue-aware starter templates, experiment-result table generation, and PDF build validation.
- Added an optional ML/LLM architecture diagram template under the shared `block-diagram` skill for neural-network, transformer, training, and quantization diagrams.
- Added an `autoresearch` progress graph helper that plots the configured key metric over experiment number with green kept experiments, gray discarded experiments, short kept-experiment labels, and a running-best line.

### Changed

- The gateway HTTP server now delegates non-Telegram, non-`/api/state`, non-`/health` routes to the web layer, which serves `/api/web/*` JSON and the built client bundle from `dist/web/` (or `src/web/client/dist` in source mode), with credential values never exposed in health DTOs.
- Seeded agent instructions and built-in prompt guidance now explain how to configure `HEARTBEAT.md` and require explicit user approval before agents modify heartbeat schedules.
- Built-in shared-skill guidance now includes `latex-paper-writer`, and the LaTeX PDF build path prefers `latexmk` while keeping a bounded `pdflatex` fallback and platform-specific install remediation.
- Renamed the shared paper research skills from `fast-search`, `pro-search`, and `deep-search` to `fast-research`, `pro-research`, and `deep-research`, including their shared skill directories, prompt guidance, and LaTeX research-to-PDF integration reference.

## [0.1.8] - 2026-04-26

### Added

- Every agent now seeds an empty `HEARTBEAT.md`, and users can enable a delayed active-agent wake-up by adding a valid `after: <duration>` line such as `after: 30m`.
- Telegram now supports `/stop` for cancelling the active routed task in the same chat or topic, saving a compact recovery summary in session memory so a later turn can resume from the last known stage.

### Changed

- `ignite` onboarding now offers OpenAI `gpt-5.5`, Anthropic `claude-opus-4-7`, and matching OpenRouter model ids in the curated model chooser.
- Supported OpenAI and Anthropic reasoning-effort defaults now use `high`, and Anthropic Claude models now also expose `xhigh`.
- `HEARTBEAT.md` now supports `notify: live` for Telegram live status during heartbeat wake-ups and `message: <plain text>` to replace the default `continue` prompt.
- After an active-agent run completes, is stopped, or times out, OpenColab can now arm one quiet per-project heartbeat wake-up in `opencolab.json`, and the background gateway process will fire one internal `continue` turn when that same agent is still active and idle at the scheduled time.
- `HEARTBEAT.md` can now opt into one compact paired-chat Telegram follow-up with `notify: digest`, so meaningful heartbeat completions, timeouts, failures, and clear blockers no longer have to stay completely silent.
- Routed provider execution now exposes a gateway-owned cancellation path so stopped Telegram runs close live status cleanly, suppress stale late replies, and avoid appending cancelled partial output as a finished assistant answer.
- Telegram long polling now dispatches consumed updates without waiting for the previous routed run to finish, so `/stop` can interrupt an in-flight task instead of being blocked behind it.
- CLI help for `opencolab gpu ssh` and `opencolab gpu ssh session` now includes concrete manual-SSH session examples for `start`, `read`, `write`, and `stop`.
- Routed Codex runs now use `codex -a never exec --json --sandbox danger-full-access`, so clone, push, and other repo writes are not blocked by the default workspace-write sandbox, and OpenAI reasoning-effort injection now preserves the correct `codex exec` argument order.
- Seeded agents now use a stronger completeness-first `ALMA.md` standard that explicitly prefers permanent fixes, searching before building, and testing before shipping when the real solution is within reach.
- The built-in `autoresearch` agent now seeds a dedicated `ALMA.md` and stricter continuity guidance so repo-contract details, repeated user corrections, rejected paths, and lessons from failed runs carry forward across experiment loops.
- Seeded agents now treat `TODO.md` as a lean live working list for current focus, top priorities, and active blockers only, defaulting to at most three open priority items and continuously pruning completed or stale entries instead of accumulating backlog or done-history there.

### Removed

- Legacy Codex default CLI arg migration support for older `["exec", "-"]` configs.

## [0.1.7] - 2026-04-06

### Added

- Anthropic provider setup now supports `oauth` mode through Claude Code login, including runtime preflight and remediation when the stored Claude session is missing or API-key auth is still active.
- Built-in `pi`-backed provider support for `openrouter` and `kimi`, including `opencolab setup model`, `ignite` onboarding, runtime env wiring for `OPENROUTER_API_KEY` and `KIMI_API_KEY`, and the upstream `kimi-coding` provider mapping used by `pi`.
- A shared `autoresearch` skill plus a built-in `autoresearch` specialist template for iterative keep/discard experiment loops over one explicitly configured repo, with explicit repo contract requirements, disposable branch/worktree guidance, and default ownership of sustained experiment-loop work by the `autoresearch` agent.
- Project-scoped `opencolab gpu ssh profile ...` and `opencolab gpu ssh session ...` commands for saving user-managed Runpod Pod SSH details, setting per-agent defaults, and running transcript-backed live manual SSH sessions.

### Changed

- OpenAI defaults and onboarding examples now use `gpt-5.5`, and the OpenRouter OpenAI example now uses `openai/gpt-5.5`.
- `ignite` onboarding and `opencolab setup model` now expose native reasoning-effort selection for supported models, currently including OpenAI `gpt-5.5` (`low`, `medium`, `high`, `xhigh`) and Anthropic Claude on the Claude runtime (`low`, `medium`, `high`, `max`).
- Shared workflow and template docs now mention `autoresearch` alongside the other built-in shared skills, and the README inspiration list now includes `karpathy/autoresearch`.
- Professor-facing built-in staffing guidance now explicitly calls out `opencolab agent create --agent-id autoresearch` when a project needs a dedicated owner for sustained experiment-loop work.
- The shared `runpod-job` guidance now defaults to a user-managed Runpod Pod workflow where the human creates the Pod, provides the `pod_id`, and the agent uses direct SSH, while keeping the OpenColab-managed `gpu server` and `gpu job` lifecycle as an explicit opt-in for `run_id`-tracked work.
- Telegram management from paired chats now centers on `/projects`, `/agents`, and `/session_reset`, with picker-based project and agent selection and session reset remaining available while project and agent creation stay CLI-driven.
- Telegram live status now waits for real runtime progress before creating a status surface, keeps private chats compact, and streams a bounded recent tool-activity list through one editable message in groups.
- Telegram live status now marks the newest visible step with `🟢` and older still-visible steps with `⚪` so the active step is easier to spot while a run is streaming.
- Routed Telegram text replies are now prefixed with the active agent id on the first line so one Telegram chat can distinguish which agent answered without polluting conversation memory.
- Routed Codex runs now normalize nested `item.*` lifecycle events and `turn.completed` into user-facing Telegram live status text instead of leaking raw protocol names such as `item.started`.
- Routed Claude Code runs now use the current `claude -p --verbose --output-format stream-json` contract so Telegram live status continues to work with newer Claude Code releases.
- Existing saved Claude-runtime provider configs on recognized older default arg sets now auto-migrate to the current streaming contract when OpenColab loads state, so upgraded installs recover Telegram live status without requiring manual model reconfiguration.
- Anthropic native reasoning flags are now inserted before the Claude CLI `-- <prompt>` separator so reasoning-effort settings do not break current Claude runtime invocation.
- Telegram final text replies are now split into ordered chunks before hitting the Bot API text limit, preserve active group topic routing, and log Telegram API status and descriptions when delivery fails instead of dropping oversized replies silently.

### Removed

- Telegram support for the older `/project ...`, `/agent ...`, and `/session reset` text command families, along with the older slash-menu aliases such as `/project_create`.
- The shared `fast-search`, `pro-search`, and `deep-search` skill docs no longer call out optional `PAPERCLI_SEMANTIC_API_KEY` and `PAPERCLI_SERPAPI_KEY` prerequisites.

## [0.1.6] - 2026-04-02

### Changed

- New/default Runpod execution targets and the `ignite` curated Runpod preset now default to the `keep_warm` auto-stop policy.
- The shared `runpod-job` workflow guidance now defaults to `NVIDIA A100 80GB PCIe`, uses `keep_warm`, and requires agents to ask whether a warm Pod should keep running after a terminal-backed run completes.
- One-link installer-managed installs now persist managed install metadata so `opencolab upgrade` can upgrade both installer-managed package installs and `--hacky` installer-managed clone installs through the same CLI entrypoint.
- Packaged installs now keep using the platform runtime root when `OPENCOLAB_ROOT` is unset instead of letting stray cwd-local `opencolab.json` or `.env.local` files silently hijack the runtime root.
- The shell and PowerShell one-link installers now warn when another `opencolab` command appears earlier on `PATH` than the installer-managed shim.

## [0.1.5] - 2026-03-31

### Changed

- Routed provider runs that hit `OPENCOLAB_PROVIDER_CLI_TIMEOUT_MS` now preserve the inbound user request and append a compact recovery note to the active session memory, so the next turn can resume from the last known stage instead of starting cold.
- The shared `runpod-job` workflow guidance now requires detached-only launches with `--wait false` for every Runpod job, returns the `run_id` promptly for later inspection, refreshes local log snapshots with `opencolab gpu job status` before reporting on a run, and reviews `bootstrap`, `stdout`, `stderr`, and `poller` when summarizing outcomes.
- Telegram now exposes `/projects` and `/agents` picker commands that return inline buttons, and the gateway can process callback-query taps to switch the active project or agent without requiring typed ids.

## [0.1.4] - 2026-03-30

### Added

- `opencolab gpu server availability --server-id <id>` now reports a live Runpod datacenter and GPU capacity snapshot for one configured target before launch.
- `opencolab gpu job exec --run-id <id> --command "<command>"` now runs one bounded remote command over the launched Runpod Pod SSH path and returns `runId`, `targetId`, `exitCode`, `stdout`, and `stderr`.

### Changed

- Bare `opencolab` help now shows the installed CLI version immediately, and `opencolab --version` / `opencolab version` print it directly.
- New/default Runpod execution targets and the `ignite` curated Runpod preset now default to the `pytorch-cu12` bootstrap profile instead of `python-ml`.
- The shared `runpod-job` workflow guidance now prefers detached launch with `--wait false` for longer jobs, returns the `run_id` promptly for later inspection, and requires failed or degraded runs to be surfaced with a clear next action.
- Runpod availability checks now surface the best current datacenter and GPU match, preserve configured fallback order, and warn about Pod-API-incompatible datacenters or known storage-provisioning failures.
- Runpod provisioning now falls back cleanly across preferred datacenters when per-location network-volume creation fails, and normalizes shorthand GPU names to the canonical Runpod GPU ids required by Pod creation.
- The shared `runpod-job` skill now teaches agents to run live availability checks before launch when stock matters, treat availability as a snapshot rather than a reservation, and distinguish launch failures from slower remote bootstrap work after SSH is already available.
- The shared `runpod-job` workflow and built-in agent guidance now teach agents to use `gpu job exec` for bounded direct Pod inspection instead of exposing raw SSH details.

## [0.1.3] - 2026-03-29

### Changed

- Packaged installs now default their runtime root to `~/.opencolab` on macOS/Linux or `%LOCALAPPDATA%\OpenColab\root` on Windows when `OPENCOLAB_ROOT` is unset, instead of falling back to the caller's current working directory.

## [0.1.2] - 2026-03-29

### Added

- npm package metadata now links the published package back to the GitHub repository, issue tracker, and changelog.

### Changed

- Provider CLI execution now defaults to a 30 minute timeout instead of 10 minutes and remains configurable via `OPENCOLAB_PROVIDER_CLI_TIMEOUT_MS`.

### Removed

- Legacy support for the `OPENCOLAB_CODEX_TIMEOUT_MS` timeout env var.

## [0.1.1] - 2026-03-27

### Added

- Windows PowerShell one-link installer support via `install.ps1`.
- Optional `--hacky` git-clone fallback mode for the one-link installers when the desired npm package version is unavailable.
- Project-scoped `PROJECT-AND-TEAM.md` shared context seeded for new/default projects and loaded into every agent prompt.
- Professor-led specialist creation guidance, including explicit `opencolab agent create --agent-id <id>` and per-agent `opencolab setup model --agent-id <id> ...` workflow references.

### Changed

- `install.sh` now fails fast on Windows and directs users to the PowerShell installer.
- Seeded agent startup guidance now requires reading `BOOTSTRAP.md` before `ALMA.md` while bootstrap still exists, preventing first-contact identity setup from being skipped.
- Seeded agent instructions now treat `PROJECT-AND-TEAM.md` as the canonical shared project context and require agents to follow its maintenance rules before editing it.
- Prompt construction now loads shared project context after `TODO.md` and before agent-local `MEMORY.md`.
- Seeded professor guidance now treats specialist hiring as a normal lead-agent responsibility with human approval, while specialist and beginner agents route staffing recommendations back through professor by default.
- `PROJECT-AND-TEAM.md` now supports recording agent roster status such as proposed, created, configured, active, paused, or archived when it matters to the project.

## [0.1.0] - 2026-03-26

Initial public npm release of OpenColab.

### Added

- Multi-project, multi-agent local research workspace with CLI-first project and agent management.
- Telegram gateway support with pairing, routing, file handling, and bounded progress updates.
- Provider runtime support for OpenAI, Anthropic, Gemini, MiniMax, and xAI.
- Shared built-in skills for search, paper summarization, grounded QA, figure extraction, block diagrams, and Runpod job workflows.
- Runpod GPU server and job management for bounded remote experiment execution.
- npm-installable `opencolab` CLI package with packaged runtime templates and shared skills.
