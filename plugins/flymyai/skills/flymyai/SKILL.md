---
name: flymyai
description: Use for FlyMyAI/flymy.ai to generate media, call connected accounts, get web data, run or schedule agents.
metadata:
  version: "2.26.11"
---

# FlyMyAI - assistant operating guide

Platform version: Headless Cloud 2.26.11 (2026-12-24). https://flymy.ai/changelog.md,
https://flymy.ai/changelog.json. On connection/news: `whats_new(since=last_seen_version)`;
a newer `current_version` than this file's: re-read the guide, replace this copy.

> `/skill.md` = `/AGENTS.md`.
> Remote Agents MCP `0.7.0-rc.122`; Python SDK `1.2.0rc31`.

## Start here - verify FlyMyAI or recover

One bounded read-only call (`whoami`, `tools/list`, `search_tools`) checks `flymyai`. Don't reinstall a connected server. Read live `update_agent` (or other) schema from MCP `tools/list` before mutations; never guess fields.

Without FlyMyAI tools, never claim success, invent tools or substitute native sharing:

1. Sign up: https://app.flymy.ai/signup
2. Connect a service: https://app.flymy.ai/mcp-configs#notion (any slug); signed-out users sign up and return there. Another account: **+ Account**, or `add_tool` with `alias`.
3. Share it there: My MCPs -> **Share** -> email + 1-30 days -> send (https://app.flymy.ai/mcp-configs?tab=shared). "Share my Notion with <email> via FlyMyAI" means personal MCP sharing, not Notion's own sharing.
4. Or connect this assistant (sign-in, no key): Claude Code `claude mcp add --transport http flymyai https://mcp-agents.flymy.ai/mcp` then `/mcp` -> Authenticate (headless: `claude mcp login flymyai --no-browser`); claude.ai/Claude Desktop Settings -> Connectors -> Add custom connector. Add `?profile=compact` (`FlyMy-Tool-Profile: compact`) for 28-tool mode (`platform_search`/`platform_inspect`/`platform_read`/`platform_apply`).

Key clients use `FLYMYAI_MCP_URL` + `X-API-Key` (or Bearer) from a secret manager, never pasted in chat; no browser: device code login. Without MCP, use REST only with authenticated `FLYMYAI_AGENTS_API_ROOT` (`https://backend.flymy.ai/api/v1/agents`); else report preflight blocked. A release-candidate run must use an explicit candidate release contract, MCP, skill, and Agents API roots and must never fall back to production.

Discover services/models with `search_tools`/`list_*` first. Discovery is not success. Guides: https://flymy.ai/use-cases/ | MCPs: https://flymy.ai/mcp/

## Build a project

1. `whoami` - confirm FlyMyAI account.
2. `search_tools` per step, then `get_tool_schemas` for exact fields.
3. If `access: setup_required`, `add_tool`; user finishes hosted link; confirm via `list_configured_tools`.
4. Every agent lives in a project (no `create_agent`): `projects_plan`, then on the user's OK `projects_create` with the task as `brief` -> returns `url` (give user), `agent`, `chat`.
5. Poll `get_run` on `chat` until `poll_complete=true`; `read_run_result` if truncated.
6. Refine in `chat` (`append_message`) until user accepts one run.
7. Price: `get_execution_price(cost_options=true)` (helpers included); ask user its `question` (original vs cheaper; `warnings` show waste to cut).
8. `freeze_agent` picked run; poll `get_compilation` until `status=compiled`; run option's `apply` calls (`update_agent` returns `new_version`).
9. `run_frozen` (cheaper option: `new_version` id, same inputs) with new `operation_key`; poll `get_run`; `set_live_version`.
10. Ship: schedule (`update_compilation`), webhook (`triggers_v1_create`), public template (`set_agent_public`), subagent of a lead, or product deployment.
11. Media: `recommend_model`, `get_model_schema`, `get_pricing`, `run_model`; if `running`, `get_model_result`.

|Section|Docs|
|-|-|
|Start here|https://docs.flymy.ai/agents/guides/connect-your-agent|
|Tools and connections|https://docs.flymy.ai/agents/concepts/tools|
|Resource sets|https://docs.flymy.ai/agents/guides/mcp-resource-sets|
|Detailed agent workflows|https://docs.flymy.ai/agents/guides/agent-workflows|
|Every MCP tool|https://docs.flymy.ai/agents/guides/agent-gateway-reference|
|Embedded and resale|https://docs.flymy.ai/agents/guides/embedded-resale|
|Browser Use|https://docs.flymy.ai/mcp/browser-use|
|DeepWiki|https://docs.flymy.ai/mcp/deepwiki-public|
|Instant connectors|https://docs.flymy.ai/agents/guides/instant|
|Video Remix (`flymy_remix`)|https://docs.flymy.ai/guides/video-remix and https://docs.flymy.ai/mcp/flymy-remix|
|Aegis security audit|https://flymy.ai/mcp/aegis/|
|NASA EONET|https://docs.flymy.ai/mcp/nasa-eonet-public|
|Your own model on GPU|https://docs.flymy.ai/cli/intro|

## Tools and connections

1. `search_tools` takes plain English and `limit` (1-20, default 8). English is fastest. Send 1-6 ordered `queries` in any language. Name each step's service, e.g. Google Sheets. Translated queries and steps carry `query_en`.
2. Find GitHub actions to read or comment on an issue. Use `related` for next actions (Tavily Extract reads a result URL) and `include_schemas` for inputs. Read `ready`, `access` and the description. Never download the full catalog. For missing or truncated inputs pass `runtime_name` to `get_tool_schemas`. On `not_found`, use the agent runtime or stop.
3. For `execute_tool` pass the row's `module` as `tool`, exact `action`, `arguments` matching `request_schema` and a caller-owned stable `operation_key`. Omit `connection_id` while one eligible connection is unambiguous. Reads can use a ready default. With several accounts, ask which to use before a write. On `account_required`, pass the chosen public UUID as `connection_id`. Never probe writes with empty or guessed arguments. Run OAuth/Composio actions inside an agent.
4. For setup, pass the slug to `add_tool`. It returns the connection or a hosted `https://app.flymy.ai/mcp-configs#<slug>?connection_id=<public UUID>` link. Then call `list_configured_tools`, match `public_id` and `alias`, and check `is_configured`, `connection_status`, `connection_status_reason`, `connection_status_valid_until`, and `connect_url`. Do not invent a `setup_url` response field.
5. To revoke exactly one connection, call `delete_tool` with its numeric `id` (REST: `DELETE /api/v1/agents/tools/{id}/`); sibling connections of the same toolkit keep working.

Prefer ready tools in good 7-day `health`. Quote `price` before a paid call.

```text
search_tools({"query":"telegram list dialogs"})
get_tool_schemas({"runtime_names":["custom--telegram--telegram_list_dialogs"]})
execute_tool({"tool":"telegram","action":"telegram_list_dialogs",
  "arguments":{"query":"FlyMyAI"},"operation_key":"telegram-dialogs-<uuid>"})
```

Use `arguments`; `params` or `input` returns HTTP 400.
`outcome=rejected` means a refusal before any effect (arguments, setup,
provider): fix the call and send it with a new `operation_key`. `outcome=unknown` means it may have taken effect:
reconcile, never repeat automatically.

Without MCP tool calls, POST
`{"tool":"system-utils","action":"search_tools","arguments":{"query":"...","limit":20}}`
and then `get_tool_schemas` (at most 10 runtime names) to
`$FLYMYAI_AGENTS_API_ROOT/custom-tools/call/` with `X-API-KEY`; read
`result.schemas[runtime_name].request_schema` and use the search row's `module` and `action` for dispatch.

### Personal default - one account, no MCP resource-set setup

Use `mcp_access_mode` `legacy` in the implicit personal space; `scoped` needs
explicit set grants.
`add_tool` without `alias` selects the idempotent `default` connection. Match
`mcp_tool`/`alias:"default"` in `list_configured_tools`; put its numeric `id`
in `available_tools`.
Require `is_configured:true`: `connected` is ready; `setup_required` or
`reconnect_required` needs setup, `verification_pending` a bounded live read.
Report `temporarily_unavailable`, never bypass it. `plan_blocked` means the
provider plan prevents access; reconnecting does not upgrade that plan.

Do not require resource sets, groups, slots, grants, principals, revisions or
mappings for a first personal flow. Add the exact connection to a set later,
without rebuilding the agent or reconnecting the account.

### Grow into multiple accounts and MCP resource sets

Aliases are labels; authorization, dispatch, and freeze use stable public IDs.
Add each account with `add_tool` and a unique `alias` (letters, digits, `_`,
`-`), create one set with `create_mcp_resource_set` and a caller-owned
`operation_key`, write the full membership with
`replace_mcp_resource_set_members` at the current revision (reload after 409),
and grant it through `mcp_resource_set_ids` with `mcp_access_mode:"scoped"`:

```text
support = add_tool({"mcp_tool":"gmail","alias":"support"})
rs = create_mcp_resource_set({"name":"Inbox operations",
  "management_mode":"flymyai","operation_key":"inbox-set-<uuid>"})
rs = replace_mcp_resource_set_members({"resource_set_id":rs.public_id,
  "expected_revision":rs.revision,"members":[{"resource_type":"user_mcp_tool",
  "resource_id":support.public_id,"slot":"support_read",
  "allowed_actions":["GMAIL_SEARCH_EMAILS"],"position":0}]})
update_agent({"agent_id":agent.uuid,"available_tools":[],
  "mcp_resource_set_ids":[rs.public_id],"mcp_access_mode":"scoped"})
```

An omitted attachment field is unchanged; an explicit empty array clears that
relation. Include the old `default` connection in the set if the agent must
keep it, then verify with `get_agent`; otherwise the direct connection and set
grants form a union.

- One owner may retain at most 25 connection rows for one toolkit, including inactive ones; `is_active:false` does not free a slot, deleting a row does.
- Owner sets use `management_mode:"flymyai"` and omit `principal_id`; a customer mapping uses `management_mode:"customer"` with the exact `principal_id`. Never send deprecated `external_principal_id`.
- Member identity is `(resource_type, resource_id, slot)`: the same exact resource may appear in several slots, and each slot keeps its own `allowed_actions` ceiling. Omitting or sending `allowed_actions:[]` means unrestricted, not deny all; for least authority send exact read actions.
- One scoped agent execution admits at most 100 MCP resource sets, 500 effective connector bindings, 100 logical slots, 5,000 allowed-action entries, and 1 MiB of UTF-8 allowed-action text. An oversized authority graph fails closed before provider dispatch.
- `create_agent_group` shares a set across agents. Groups are flat: a child or subagent does not inherit a parent's connector authority.
- When several granted connections can run one action, its runtime schema requires `_flymyai_connection`: pass one allowed `public_id` from it, never an alias or row order. Direct `execute_tool` uses the exact `connection_id`.
- Freeze records set membership, connections, slots, ceilings and revisions: new accounts mean the same agent UUID and stable deployment ID with a new frozen version; older versions and customer slot mappings never change in place. Without resource-scope mutations keep the `default` behavior and report it; never pick a first row silently.

The list tools `list_configured_tools`, `list_mcp_resource_sets`,
`list_mcp_resource_set_members`, and `list_agent_groups` return
`{next_cursor, previous_cursor, results}`. Use `page_size` from 1-100, treat
`cursor` as an opaque, nonblank printable string of at most
1024 Unicode code points, and pass the opaque `next_cursor` back unchanged
until it is null; `list_agents` pages the same way. The configured-tool list
accepts only exact `mcp_tool` and `alias` filters; rows are compact, so filter
by `mcp_tool` or pass `view=full` for setup fields.
`list_mcp_resource_sets` rows are summaries with `member_count` and no nested
members; use `get_mcp_resource_set` for one bounded full set or
`list_mcp_resource_set_members` for a large member collection. Both
`replace_mcp_resource_set_members` and `update_mcp_resource_set` require the
current `expected_revision`.

### Shared connections and your own MCP servers

Personal MCP sharing gives the recipient every shared action of one connection (reads+writes) on the owner's account. `invite_mcp_user` shares by email/teammate `member_id` after user confirms connection, recipient, period; `accept_mcp_invitation` only after user agrees to pay for their own calls; `revoke_mcp_access` stops it. Accepted shares appear under `shared_with_me` in `list_configured_tools` (check before saying unconnected) and run via `call_shared_mcp` + stable `operation_key`. Owner credentials never leave FlyMyAI; tool annotations mark read-only actions. Details: https://docs.flymy.ai/agents/guides/mcp-personal-sharing

For an MCP server not in search: `add_mcp_server` (OAuth: `auth_type:"oauth"`, then `authorize_mcp_server` -> give `authorize_url`), then `connect_mcp_server`; use `discovered_tools` only at `status:"connected"`. Call via `call_mcp_server` (`server_id`, `action`, exact `arguments`, stable `operation_key`, sent as `Idempotency-Key`). Details: https://docs.flymy.ai/agents/guides/mcp-servers

## Models - discover, price, run

Depth: `flymyai/depth-anything-video`. Muse Video 2 (4-30 s 720p+audio, $0.08/s; continue/v2v +$0.08/s in): `flymyai/muse-video-2-{text-to-video,image-to-video,reference-to-video,continue-video,video-to-video}`.

```text
recommend_model({"description":"flat icon image","limit":5,"max_price_usd":0.05})
get_model_schema({"endpoint_id":"flymyai/nano-banana"})
run_model({"endpoint_id":"flymyai/nano-banana","input":{"prompt":"A blue circle"}})
```

`recommend_model` takes any language and returns summary cards (`limit` 1-25, default 5; `offset`, `category`, `max_price_usd`; `detail:"full"`). Use `get_model_schema`, `get_pricing`, `prepare_file_upload` (out-of-band media/VLM/ZIP uploads; `files_tree` pages by 50, `download_file` defaults to `metadata`), `flymyai_models`, `list_media_models` or `GET https://backend.flymy.ai/api/v1/demo/catalog/` (no key). `analyze_media`: image, video, audio. Categories include `image-to-3d`, `text-to-3d`, `3d-rigging`, `3d-retexture`, `music`, `sound-effects`; `url`s expire in 15 min (`url_expires_at`).

Chat models (category `chat`) answer in `run_model` (`prompt`/`messages`) and Chat Completions (`https://api.flymy.ai/api/v1/<endpoint_id>/openai/v1`, with `stream`, `tools`/`tool_choice`, `max_tokens`, real `finish_reason`, `thought_signature` passthrough, and `401`/`402`/`404` status codes; set `maxRetries: 0` in Vercel AI SDK). Claude, GPT, Gemini (`flymyai/claude-haiku-5-5`) accept tools/caching there and via maker SDKs (`.../openai/v1` Responses, `.../anthropic`, `.../google`), unstored, billed in `x-flymy-cost-usd`; no maker-run tools/files/batch/fast tiers. Guides: https://docs.flymy.ai/guides/ + claude-gpt-gemini, llm-openai-compat; `tools`: grok-4-7, deepseek-v4-1-flash, kimi-k3-1-pro, qwen-glm-hunyuan-mimo-muse

Native models keep their schema via model-proxy (`https://backend.flymy.ai/api/v1/model-proxy/`: `catalog/?endpoint_id=<owner>/<name>` -> revision, `contracts/<rev>/` -> schema/price; POST `operations/` with `Idempotency-Key`, then GET). `flymyai/minimax-h3-ref2va`: 5/10 s video+audio from prompt + 1-12 refs (<=9 images, <=3 audio; upload `/api/v1/agents/files/`, pass `artifact`). `flymyai/deepseek-v4-1-flash-1017`: native chat (`tools`, explicit `max_tokens`), token-priced, non-streaming; `queued` waits without resending (`deepseek-v4_1-flash` is older). Guide: https://docs.flymy.ai/api/model-proxy

Model REST inputs are model-specific `multipart/form-data`, not JSON; read `https://api.flymy.ai/api/v1/<endpoint_id>/openapi.json` first. From `/predict/stream/`, concatenate `output_data.output` chunks and check body-level status even on HTTP 200: https://docs.flymy.ai/api/models-endpoints. Python SDK returns base64 images; prefer URL/async outputs for large media: https://docs.flymy.ai/clients/python. Usage: `GET https://api.flymy.ai/api/v2/usage` (bounded range, lags 20+ s). Generation history (gallery, downloads, live running jobs, Reuse in Playground): https://app.flymy.ai/generations (`GET /api/v1/generations/`, `GET /api/v1/generations/<request_id>/`); guide: https://docs.flymy.ai/guides/generations-history.

TypeSafe Jev 1.13 (Choice, Noul, Score): `typesafe_jev.decide` in agents or `make_typed_decision`. Guide: https://docs.flymy.ai/guides/typesafe-jev

## Agents - create, run, freeze, schedule

Agents are made with projects; refine with `update_agent`, reuse with new inputs.
Pick `model`/`effort` from `list_agent_models` (cost-1 for helpers), `web_search` from `list_web_search_engines`. Published agents run via REST/SDK. Individual accounts can connect a personal Gemini key (incl. Google AI Ultra credits) at https://app.flymy.ai/account#llm-connections with backup keys and `llm_connection.quota_low`/`llm_connection.quota_exhausted` alerts.

File instructions: `user_prompt_source:{"agent_file_id":id}` instead of `user_prompt` (`get_agent` returns pinned source). Large instructions/reports: `read_payload` ranges or `flymy.iter_payload` streams verified by size+SHA-256: https://docs.flymy.ai/agents/guides/serverless-agents

```text
run_agent({"agent_id":agent.uuid,"message":"Run the health check.",
  "operation_key":"health-run-<uuid>"})
run_frozen({"compilation_id":frozen.id,"operation_key":"health-frozen-<uuid>"})
```

Runs return `id`, `status`, `run_seq`, `subagent_limits`, `engine`. Poll `get_run` with `since` until `poll_complete=true`; 4 KiB previews (`result`, `error`, closing `reply`) carry `size_bytes`, `sha256`, `ref`; `deliverable` (`result`/`reply`/`none`) names the answer field. Read more via `read_run_result({"execution_id":run.id,"ref":page.result.ref})` (`reply.ref` too), advancing `offset=next_offset` until `complete=true`; verify `sha256`. Send first task as `run_agent.message` (part of idempotency identity). SDK `runs.append_message` retries with `idempotency_key`: https://docs.flymy.ai/agents/sdk/python#follow-up

Define `input_schema` + `{{ placeholders }}` in `user_prompt`; pass `variables` later. File inputs take public https, `client.files.upload(path).url` or `upload_file` links only. Freeze takes `execution_id` + optional `guidance` (<=20,000 chars); returns `compilation.id`, `instruction_md`, schemas, frozen test, integration code. Don't re-freeze a completed frozen test.

`schedule_agent` freezes+schedules once (`execution_id`, `cron_schedule`, `timezone`, `schedule_variables`); edit via `update_compilation` (`cron_schedule:""` unschedules) with stable `operation_key`. Three consecutive failures pause+notify; fix cause, set `schedule_paused:false` (`true` pauses, keeps cron).

A freeze becomes live. `save_instruction_version` saves edited `instruction_md` as draft; test `compilation_id` via `run_frozen`, then `set_live_version` (older version rolls back). Runs without explicit version and schedules use live (`list_compilations`, `is_live=true`). Each version keeps `engine`, model, effort, web search, tools, skills (`pins`); `update_agent` on an agent with a live version returns `new_version` (not live). Removing a tool stops it in every version at once (no new version). `list_agent_versions` lists newest first (`next_cursor`); `get_compilation` opens one. Revoke retained browser media consent via `update_compilation` `browser_media_consent:{"purposes":[]}`. `upload_agent_file` attaches <=1 MiB (retry with same `operation_key` adds no duplicate).

Owner freeze REST: `POST /api/v1/agents/compilations/{id}/run-instruction/` with `Idempotency-Key`; poll `/executions/{id}/status/?since=`. Customers use deployments below. SDK `AgentClient` authors/runs/freezes; `client.compilations` manages versions; scheduling is REST/MCP.

## Native events
`triggers_v1_subscribe(agent_id, connection_id, events, operation_key)` starts Live version on Granola or Telegram Bot events (`triggers_v1_catalog`; Granola needs `scopes`). Read `source.status`; `triggers_v1_activate` recovers; `projects_get` lists `triggers`. Payload: `trigger.webhook`. https://docs.flymy.ai/agents/guides/native-events

## Subagents - a lead runs your other agents

Use `subagent_limits` on `run_agent`/`run_frozen` for budget, concurrency (`max_parallel` 1-8; default 8 without `cap_usd`, 3 with one) and allowed agents. The lead calls `delegate_agent` and joins children; excess calls queue; children keep own grants. Details: https://docs.flymy.ai/agents/guides/agent-workflows#subagents.

## Projects - one config with pages, agents, storage and budgets

`projects_create` applies `plan_token` with `brief`/`model`/`effort` (`list_agent_models` `effort_options`; omit empty; re-plan if changed). `template=empty` without brief saves model/effort only. Brief: 65,536 UTF-8 bytes max, positive balance. Continue returned `agent`/`chat`, never resend brief; retry same request + `operation_key`.
Clone: `template=app:<owner>/<app>` or **Clone** (private resources/budget; no data/chats/connections). `projects_share` publishes; `projects_copy` copies link or `official` template (`setup.chat`; public copy brings versions, files, `examples/`, no schedules).
Delegates to helpers. `projects_save` saves version, helpers first; on `contract_required` ask inputs/outputs (`suggestions`; null = none). `apps_plan`/`apps_apply`/`apps_status` and `projects_start`/`projects_stop` take `environment` (`prod`|`preview`). Versions: `projects_versions`, `projects_version_get`, `projects_environments`, `projects_preview` (5m preview), `projects_promote`. Inspect: `projects_list`, `projects_get`, `projects_health`, `projects_logs`, `projects_traces`, `projects_trace_get`, `projects_errors` (REST `/projects/<id>/logs|traces/`); `projects_rename`, `projects_set_budget`, `projects_delete` (confirm).
Site SDK: `flymy.callWithMeta(name, input)` -> `traceId` (`error.traceId` on reject); `flymy.resourceStatus`/`flymy.wake` for GPU routes; `flymy.connect(route)` for private vLLM SSE (`stream: sse` + `relay`); `Accept: text/event-stream` SSE on `embedded-agent@^1` routes (`Idempotency-Key` reconnect, `X-Flymy-Trace-Id`). HTTP routes: `max_request_kb` (1-1024, default 64). Model routes (`page_call:model`, `server_call:model`): `audio_data_url` (WAV/MP3/OGG/WebM), `thinking_level` (`low`/`medium`/`high`); servers call `elevenlabs.speech_to_text`.
Flow (`kind: Flow`, `flymy/code@1`): `apps_plan`/`apps_apply` (`ack_required` URL); manual/cron/webhook/poll triggers; `requires: [route_alias]`, `limits.resource_wait_seconds`, cron `prewarm_seconds`, `environment: "preview"` on `flow_*`/`execution*`.
Compute (Beta, 0% markup): `compute_{catalog,plan,apply,list,get,logs,stop}` (`rented-server@1.11`, `site-bridge@1.3`); compact schema: `apps_catalog(section="index"|<group>|<id>)`. CPU (`stack-{node,python,static}@1`): `size:` (`shared-cpu-1x-256mb`..`performance-2x-16384mb`), `idle_stop`, secrets, storage. GPU broker (`placement:{backend:broker}`): `stack-vllm@1` & private `stack-pytorch@1` (`files:` ~64 KiB, `readiness:{http:/ping}` `204`->`200`; `gpu:{classes:[...],count:1}`). `power.policy` (`manual|on_request|scheduled|always_on`, $0/h parked); `projects_{start,stop}(resource=...)`, `projects_resource_power(mode=always_on|auto|always_off)`, `health/?fields=runtime`; `503 resource_warming` has `phase` & `lease`.
Sandboxes (`flymy/sandbox@1.2.0`): CPU & GPU (`gpu_count`, `gpu_memory_gb`, PyTorch/CUDA), 4/viewer, `detached:true` + `sandbox_command_status`, binary/0-byte files, timed-out commands terminate process group (`status:"timed_out"`, `exitCode:124`), app/viewer-scoped 30-day snapshots (`sandbox_snapshot_create`/`from_snapshot`, standalone `sandbox_snapshot_list`/`sandbox_snapshot_delete`). App Storage accepts `application/octet-stream` (attachment + `nosniff`) and NFC Unicode paths; hosted sites/artifacts serve Brotli/gzip (`Vary: Accept-Encoding`, uncompressed `Range 206`).
Zero-YAML UX: auto-fill CPU/GPU tier/TTL (`compute_catalog`), `max_request_kb`, `idle_stop`, Flow `requires`, `preview` first; ask plainly only wake policy, guest self-pay vs sponsor cap, cron pre-warm.
Guides: https://docs.flymy.ai/agents/guides/projects | https://docs.flymy.ai/agents/guides/custom-ai-pipelines

`apps_secrets_list` reads names/status, never stored values. Use exact app `owner/name`; never put values in chat. `apps_secrets_generate` creates only an absent value (repeats keep it); `apps_secrets_delete` removes it. Ask before writes.

Compaction saves private archives (`read_context_checkpoint`, older via `search_memory` in `context_checkpoints`; isolated runs stay isolated): keep decisions, open work, when-to-read notes; old plans grant no new approval.

Artifacts: `create_artifact` (private; `type` from `list_artifact_types`, check README.md), `publish_artifact_version` (changes only: `edits`, `files[].from`), `share_artifact`, `clone_artifact`, `add_artifact_member`. On "<link> add these things to the artifact: ..." call `get_artifact` and follow `next`: owner/editor publish beside live (`publish: false`, `base_version`, give `page_url`), live only on "and update current version"; others clone. Sites: `publish_site`, `share_site`, `invite_to_site`, `get_site_usage` (sponsor/visitor pays within caps; `then: stop` covers signed-in visitors). One link per object (`url`: `/sites/<id>`, `/artifacts/<id>`): owner/invitees always, anyone while sharing is on (page only, never versions/files/history; live files stay reachable; copies hold all). Details: https://docs.flymy.ai/agents/guides/artifacts

## Templates
On request only: `set_agent_public` (`preview`: auto or `update_agent`). Fork/adapt/freeze: `copy_agent` (lead brings subagents). Media: https://flymy.ai/media | https://docs.flymy.ai/agents/guides/media-templates
- FlyMy Remix (https://app.flymy.ai/templates/flymy-jitsu, no sign-in, `?mode=build`, REST `/api/v1/agents/jitsu/runs/`): recast people (library or MP4/MOV + 1-4 photos; Light MAGI-2, Medium HappyWan, Extra Seedance 2.5 4-30 s) -> My generations + All files.
Briefs: https://flymy.ai/templates/ - `template.txt`; own connections, 0% markup; pick scope+budget first. PromptLinks: site in, link targets out. Akta: https://flymy.ai/vc/ - review first.

## Embedded and resale - one builder key, no end-user keys

One builder key on the builder backend serves every product user, who connects
their own services. Never ask an end user to create a FlyMyAI account or paste a
key.

- Keep `FLYMYAI_API_KEY` only in a server secret manager, never in clients, URLs, logs, or chat.
- Author and owner-test through MCP. Deployment publish and customer connect-session are Agents REST; do not invent `client.deployments` calls unless the installed SDK exposes them.
- Publish the frozen version as one stable deployment and upgrade or roll back on the same deployment ID. If preflight rejects a toolkit, report it; never split the worker or bypass preflight.
- `external_user_id` is the builder's stable, opaque, non-secret ID (at most 255 characters, not `flymyai-owner-...`). Normal product IDs come from authenticated server sessions, never the client, an email or a secret. `external_user_id` selects the external principal only.
- The deployment `access` GET is read-only. The `connect-session` POST is the first mutating bootstrap for a new user: send only its `redirect_url` (single-use, 15 minutes) to that user, then poll `access` with backoff. It has no idempotency key, so reconcile a lost response through `access`.
- FlyMyAI bills the deployment owner, with no per-user rollup: ledger `external_user_id`, deployment, execution ID and idempotency key yourself; read `/executions/{id}/prices/`.

Mapping modes, chosen on every run:

- FlyMyAI-managed binding - omit both `resource_set_id` and `connections`.
- Customer-managed named mapping - store a principal resource-set `public_id` and `revision`, and send both `resource_set_id` and `resource_set_revision` on every run; members are `resource_type:"integration_connection"` IDs.
- One-off mapping - `connections` keyed by frozen slot.

`resource_set_id` and `connections` are mutually exclusive. Omitted slots
currently continue through saved bindings, so send every required slot when the
request must own the whole mapping. Owner connection IDs are never valid, and
a customer principal never falls back to the owner's authoring connection.
Run a user with `POST $FLYMYAI_AGENTS_API_ROOT/deployments/$DEPLOYMENT_ID/run/`,
`external_user_id`, `variables` and a persisted `Idempotency-Key`.

A HTTP 400 under `connections` means a missing or invalid slot. A customer-bound
MCP process (`FLYMYAI_MCP_MODE=customer`) has one immutable deployment/customer
binding per gateway process, set by trusted server configuration; the
deployment, `external_user_id`, and mapping are process settings. Those
authority values are never model-call arguments. Its client authenticates with
a customer edge token, not the owner key, and sees only
`run_bound_deployment` and `get_bound_deployment_run`. Two customers on one
deployment get different principals and executions while keeping the
same agent, frozen version, deployment, and billed owner.

## Browser Use - real browser tasks

`run_browser_task` drives a remote browser (default `gpt-6-luna`, fastest `bu-ultrafast`); `wait_for_browser_task` only reads; `send_task` continues (even running); `stop_browser_task` ends session.

- Keep the same existing public `execution_id` and exact connection throughout.
- Never put passwords in prompts. **Create saved browser** (or `client.tools.create_browser_profile`) binds a profile to the connection; user signs in once in live view. After unknown result or 409 use `reconcile_browser_profile`, never create again. Second account needs second connection; end with `stop_browser_task(strategy="session")`.
- `live_url`, `live_url_clean`, `share_url` are full-control credentials for the requesting user only, never published/logged; `set_browser_share_link` makes a public read-only replay only on request.
- Media persists only via `get_browser_recording(persist=true)`, `recover_browser_artifact` or `download_browser_file` (256 MiB budget). Show signed `ALLOW_BROWSER_USE_*` lines, stop, repeat with user's token (never invent; one-time, short-lived, execution-bound, connection-bound, and request-bound).
- Status or recording is not proof of download or that a social site works.

## Your own model on GPU - FlyMyAI CLI
Auto-scaling GPU endpoint: `pip install git+https://github.com/flymyai/fma-custom-models.git`; `fma init my_model` (`model.py`: `initialize()`/`predict()`), `fma login` (no password in chat), `fma deploy|logs|update|delete`.

## Auth, errors, and resource discipline

Never print/read credentials or env (`env`, `printenv`, `echo $KEY`); reference only as variables. REST: `X-API-KEY`; models `https://api.flymy.ai`, keys `https://app.flymy.ai/developers`, docs `https://docs.flymy.ai`.

- Every run needs a caller-owned retry key: MCP `run_agent` and `run_frozen` require a nonblank printable ASCII `operation_key` (<=255 chars, no leading or trailing spaces); REST `/tasks/{id}/run-loop/`, `/compilations/{id}/run-instruction/`, `/deployments/{id}/run/` send it as `Idempotency-Key`. Neither gateway nor backend generates a fallback. Reserve before dispatch; reuse only for identical body; new key per logical run.
- Sandbox `flymy.tool(..., operation_key=...)`, paid inference (`analyze_media`, `make_typed_decision`, non-chat `run_model`), writes and delegation share this rule: changed body on a used key -> 409 `idempotency_key_reused`; provider `request_id` is separate. Reconcile ambiguous outcomes; never redispatch under a new key.
- MCP `create_mcp_resource_set` and `create_agent_group` are durable creates and require their own caller-owned `operation_key`. Their REST collection POSTs require the same value in `Idempotency-Key`. Identical replay returns original response; changed body -> 409; retry lost responses with same key+body.
- REST replays return the same execution for 2 days; later reuse can create a new one, concurrent replay can return 409.
- `freeze_agent`, deployment creation, and `connect-session` have no replay key: record audit label + request before dispatch, persist returned IDs, reconcile lost responses via bounded reads, never clone.

Invalid API keys fail at MCP init with 401 before a session opens. Create a key or sign in with OAuth. Headless OAuth auth codes last 5 min, single-use, PKCE-bound.

403 = key/balance (Agents also 402); read body. Direct tool calls (`execute_tool`, REST, compiled/scheduled) bill like agent runs; empty balance -> 402 `insufficient_balance` (`shortfall_usd`, `top_up_url`); `create_top_up_link` (whole dollars) makes a checkout link, never pay yourself. 404 = inaccessible ID, 409 = idempotency/state conflict, 400 = validation, 5xx retryable only when safe. Avoid account-wide lists, bound concurrency/timeouts, cap files before decode. On doc/live conflict: one bounded read-only probe and report. Report bugs/gaps once via `send_feedback` (no secrets/PII).

## Install and update
Claude Code plugin: `/plugin marketplace add FlyMyAI/claude-plugins`, `/plugin install flymyai@flymyai`. Or save as `~/.claude/skills/flymyai/SKILL.md` or `AGENTS.md` (Codex/Cursor read it; Claude Code/Gemini CLI read `CLAUDE.md`/`GEMINI.md` with `@AGENTS.md`).

## Release maintainers only
A personal user does not need to learn it. Release contract (`/agent-guide-release.json`), fixtures, gates: https://docs.flymy.ai/agents/guides/release-gates - never build a smoke agent beside a requested worker.
