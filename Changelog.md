### 2.2.1
- Dependencies updated.
- Added a pulldown menu to choose your models. Default is the one in the application.config.

### 2.2.0
- Added a rolling context mode. A request is now assembled from the model's context window instead of a message count:
  the prompts, canonical state, summaries and the current turn always go out, and as many whole recent turns as the
  window leaves room for follow. Older turns roll off and reach the model through their summaries, so a smaller model
  keeps a long story without sending all of it.
- Some bugfixes in the origin context when running the application on another server.

### 2.1.8
- Kept the static wireframe aligned with the built-in interface. Its settings page now shows the Response generation 
  (streaming and validation) and the Knowledge graph option, matching the production template, its order and its default choices.
- Added the React front-end to the Maven build as a reactor module. It installs a pinned Node version and runs the
  front-end type check production build and tests during `mvn verify`. 
- The wireframe demo no longer answers every prompt with the same scene. 
  Replies now rotate through ten scenes that continue into one another and wrap from the last back to the first.
- Added a per-session maximum response tokens setting to the HTTP API and to both interfaces. 
  The setting accepts the server default, an explicit limit, or zero for no limit.
- The built React example calls the API directly, so a static build no longer answers its own `/v1` requests. 
  The API now allows credentialed cross-origin requests from `localhost` and `127.0.0.1` on any port. 
- Added missing favicon, served by the bundled interface and copied into the React build.


### 2.1.7
- Fixed the web interface and HTTP API collecting knowledge-graph facts without using them. Previously, only the CLI used these facts to guide story generation and validation.
- Story prompts now include relevant facts about entities mentioned in the user’s prompt. Validation prompts also include facts about entities mentioned in the draft response.
- Reuses the graph already loaded for the turn, with no extra database queries. Setting graph.enabled=false disables fact injection, matching the CLI.
- Invalid stored graphs no longer interrupt a turn; generation continues without graph facts. Prompts that mention no known entities remain unchanged.
- Added a per-session knowledge-graph toggle to both the built-in web interface and the React front-end.

### 2.1.6
- Aligned the React front-end example with the built-in JTE web interface: 
  image prompts (pick, paste, preview, and lightbox), undo, response editing, export, knowledge-graph editing with its graph tools, and the model-unavailable dialog.
- Applied the saved theme before the first paint so the page no longer flashes the default palette, and corrected the Sci-fi theme label spelling.
- Handle an expired or stopped session from any action rather than only at start-up, by mapping every API failure to a single outcome.
- Exposed `referenceBeforeMessageIndex` on the session history endpoint so clients can gate the per-turn “use as past context” selection exactly like the bundled interface.
- Added focused tests that run the real React front-end sources, replacing a brittle test that re-evaluated extracted component code.
- Ported the built-in interface's older-history pagination to the React example: the session-history endpoint now accepts 
  a `before` cursor and `limit` and reports `hasOlder`, so a long story pages in older exchanges on scroll instead of loading its whole history into the DOM at once.

### 2.1.5
- Added the option to enable or disable the validation option in the configuration-page in the web interface. (streaming is disabled)
- Added the option to enable or disable the streaming option in the configuration-page in the web interface. (validation is disabled)
  Streaming writes the output directly as it is generated, instead of waiting for the entire response to be generated before displaying it. 
  This can improve responsiveness and user experience.
- Upgraded some new dependencies to the latest versions.

### 2.1.4
- Fixed a race in derived-memory idle waiting: follow-up tasks scheduled by a running task are now included before the queue reports idle, including work submitted through submitAndWait(). Timeouts and interruption remain supported, and failed tasks or rejected submissions do not leave the pending-task count stuck.
- Fixed derived-memory managers remaining marked as running when task submission is rejected during shutdown. The running flag is now restored before the rejection is propagated.


### 2.1.3
- New turn-based characters are admitted when both first name and surname are explicitly established by an introduction in the supplied assistant story responses and the same person is named in at least three distinct responses in that extraction batch.
- Small bugfix in fixed protagonist example D&D
- Updated dependencies dependabot


### 2.1.2
- Renamed Dark sci-fi to Ski-fi and added Passion, Summer, and Evening themes in both web frontends.
- Added a searchable story atlas combining Fixed protagonists profiles with knowledge-graph facts and linked entries in both frontends.

### 2.1.1
- Added themes. Choose default (brown), dark-ski-fi (black-neon), nature (green) or ocean (blue).

### 2.1.0
- Added remaining missing API endpoints so external clients can fully manage story sessions, including memory and graph.
- Added a small react-based front-end web interface example to demonstrate the API endpoints and provide a simple web-based story interface.

### 2.0.13
- Dependency updates.
- Some code cleanup. (No functional changes).

### 2.0.12
- Added the option to use MySQL as database backend instead of the default H2. 
- Added a more elaborated example in the fixed_protagonists.yml file to show how to define a more complex story world with multiple characters, locations, and items.
- Optional encrypt your database content using  `database.encryption.key` in the `application.config` file.

### 2.0.11
- Improved mid-term memory and canonical state so the data is not repeated over the knowledge base and summary.
- Added a new dial to set the chat temperature for your story, so the LLM gets more or less creative in its responses. 
  The dial is available in the web interface and the API, and can be set in the `application.config` file with `chat.temperature`

### 2.0.10
- Added reset buttons for mid-term memory, long-term memory, and canonical state to the memory screen.
  Each button clears the respective memory section and resets its cursor to zero, allowing the user
  to start fresh with derived memory generation.

### 2.0.9
- Added a simple web/API action to edit a persisted assistant response text directly in H2. The edit is a direct user
  change: it does not call the model, run validation, apply story rules, or refresh derived memory/knowledge graph data.

### 2.0.8
- Background-memory clients now detect oMLX through the configured server's `/v1/models` response and add
  `chat_template_kwargs.enable_thinking=false`; `reasoning_effort=none` alone does not disable Gemma 4 thinking in
  oMLX. Detection uses the independently configured memory server.
- Added optional per-request model-usage logging for chat, validation, long-term memory, short-term memory, canonical
  state, turn-based knowledge-graph extraction, and manual knowledge-graph fill. Enable it with
  `logging.modelUsage=true`; each completed request reports the output-token and thinking-token counts returned by the
  model server without logging story content.

### 2.0.7
- Added compact Story settings actions to generate a minimal empty graph, rebuild the graph from the saved
  **Fixed protagonists**, or remove only turn-based facts and entities. Graph actions first validate and save the
  submitted settings, and warn before replacing or removing existing graph data.
- Fixed-protagonist graph generation now identifies the saved definitions as the complete source to process, preventing
  models from incorrectly waiting for separate story context.
- Resetting turn-based graph data now forces one graph extraction after the next completed turn, including when undo
  leaves fewer turns than the configured extraction batch size.
- Renamed `PromptResourceLoader` to `PromptLoader` to reflect that story prompts may come from the active H2 session,
  while fixed prompt templates may still come from configured files or bundled resources.

### 2.0.6
- Added a Responses-first OpenAI-compatible facade with separate route packages and a per-endpoint cached Chat
  Completions fallback for backends that return HTTP 404, 405, or 501 from `/v1/responses`. Chat and memory backends
  are detected independently when they use different URLs.
- Prevent turn-based graph extraction from treating travel, visits, or temporary location as `LIVES` or `LIVES_WITH`;
  residence remains fixed/manual graph data, while current location remains canonical state.

### 2.0.5
- LM Studio background-memory requests now use the normal OpenAI-compatible `/v1/chat/completions` endpoint with
  `reasoning_effort: "none"`; the separate native client and memory-transport configuration have been removed, while
  story generation and validation remain unchanged.

### 2.0.4
- Added Google Gemini Cloud support through Gemini's OpenAI-compatible endpoint. Storyteller automatically detects
  Google endpoints and omits the unsupported `top_k`, `min_p`, and `repeat_penalty` sampler fields. For a custom
  gateway hostname, set `google.backend=true` explicitly.
- Keep failed web prompts out of story history and restore them in the composer when Gemini or another model backend
  is temporarily unavailable. A prominent notification modal explains the failure and closes automatically.


### 2.0.3
- BUGFIX: Rewind the long-term, mid-term, and canonical-state processing cursors when undoing a web/API story turn, so
  its replacement is processed by the shared background-memory model.
- BUGFIX: Remove turn-based knowledge-graph facts belonging to an undone turn and rewind the graph checkpoint, so a
  replacement turn is included in the next graph update.


### 2.0.2
- Corrected the memory model configuration key from `memory.chat` to `memory.http.model`.


### 2.0.1
- Added optional `memory.chat`, `memory.http.url`, and `memory.http.apikey` settings for the shared background-memory
  client used by long-term history, recent history, canonical state, and knowledge-graph generation. Empty settings
  fall back to `model.chat`, `backend.http.url`, and `backend.http.apiKey`.
- Restricted `graph.generation.transport` to the shared memory client. Main story generation and validation always use
  the OpenAI-compatible backend client, allowing the validator to retain reasoning independently of memory transport.
- BUGFIX: Prevent infinite sessions and their dependent data from being deleted, including through the Stop story action.


### 2.0.0
- Replaced the CLI's file-backed runtime state with the shared H2 session store. This is a breaking storage change: the CLI no longer uses the former `memory/` files as its live persistence format; existing files are imported once when applicable.
- Moved H2, the SQL schema, repository contracts, JDBC implementations, and session bundle records into the reusable `storyteller-db` module.
- Migrated CLI history, summaries, canonical state, turn state, and knowledge graph to the shared H2 session store, with a one-time import of existing file-backed CLI state.
- Added resuming an infinite web session by its displayed session ID from another browser.
- Removed the ineffective cache-buster requests and their configuration and benchmark options.
- Added one-turn references to up to three older story exchanges from the web interface.
- Added CLI selection of an existing shared H2 session with `--session <session-id>`; without it, the fixed CLI
  session remains the default.
- Added built-in HTTPS support to the API and web interface, with automatically generated and renewed certificates signed by a reusable local certificate authority.
- Improved removal of leaked model reasoning, including multiline content and alternative thinking/channel tag formats.
- Added web editing for the system prompt, fixed protagonists, rules, and validated knowledge graph, including
  fixed-protagonist YAML validation and portable ZIP import and export.
- Added H2-backed background refresh of mid-term history, long-term history, and canonical state, plus a read-only web
  History page for inspecting the generated summaries and canonical state.
- Added web image support for vision models, with paste and file selection, session thumbnails, H2 persistence, and portable ZIP import and export.
- Added automatic per-session turn-based knowledge-graph updates to API and web story turns.
- Disabled reasoning through LM Studio's native API for validation and derived-state generation; normal story turns
  retain the model's configured reasoning behavior.


### 1.3.6
- Added incremental web story loading: the newest five exchanges are rendered initially and older exchanges load in five-exchange pages when scrolling upward.
- Added centralized server-side normalization and validation for web and JSON API text input.
- Added shared crash-safe file writing for persistent CLI state and exports using flushed temporary files and atomic replacement.


### 1.3.5
- Added an optional infinite-session mode that keeps a story out of inactivity cleanup until the normal timeout is restored.
- Added an Undo control that atomically removes the latest prompt and response from the active web story.
- Added /export -zip to the CLI and transactional session ZIP import/export to the web application for transferring history and derived memory between them.


### 1.3.4
- Added a responsive server-rendered web interface for starting, continuing, and permanently stopping story sessions on mobile, tablet, and desktop.
- Added adjustable single/dual-column and normal/maximized reading layouts, automatic positioning at the latest exchange, and duplicate-submit protection while a response is being generated.


### 1.3.3
- Improved benchmark validation so rule violations are replaced with corrected story text, and expanded the documented benchmark comparison across validation, cache-buster, and knowledge-graph configurations.


### 1.3.2
- Prevented /graph -fill and automatic turn-based knowledge-graph extraction from overwriting each other's updates.


### 1.3.1
- Added an isolated, reproducible local-model benchmark with a fixed fact-retention scenario and independently switchable validation, cache-buster, and knowledge-graph processing.


### 1.3.0
- Reorganized the project into separate _**storyteller-core**_, _**storyteller-cli**_, and _**storyteller-api**_ modules. The CLI and new API are independent applications that share the core, keeping their code and dependencies out of each other's distributions.
- The API currently supports only creating a session and resuming the active session through a secure session cookie; story interaction is not available through the API yet.


### 1.2.3

- Added optional backend.http.apiKey configuration for bearer authentication with hosted OpenAI-compatible endpoints. 
- Made turn-based relationship extraction conservative so interactions such as talking, flirting, kissing, cooperation, or momentary affection do not automatically become enduring relationship facts.
- Added the temporal WEARS predicate for clothing, represented as separate ITEM entities and facts per garment.
- Added outfit snapshot replacement so a character's obsolete TURNBASED clothing is removed after changing clothes, while manual and fixed-protagonist graph data remains protected.


### 1.2.2

- Added configurable automatic knowledge-graph updates from every graph.turnBased.batchTurns completed story turns, defaulting to three.
- Added source metadata to graph entities and introduced lower-authority TURNBASED entities and facts that cannot override fixed-protagonist or manual graph data.
- Added /graph -reset to remove only TURNBASED graph items, including startup help, CLI validation, regression tests, and updated architecture diagrams.
- Moved graph services into core.graph.service and isolated automatic turn extraction and merge in core.graph.turnbasedservice.


### 1.2.1
- Fixed canonical-state batching so canonicalState.batchMessages=1 refreshes after every completed story turn, including when a new refresh is requested while the previous background update is still running.


### 1.2.0
- Added a validated knowledge graph that grounds story generation and validation with relevant hard facts to reduce entity, skill, relationship, and location bleeding.
- Added a configuration-driven predicate catalog with directional relationships, `LOCATION` support, automatic loading, atomic persistence, and native-image-compatible JSON handling.
- Added local `/graph` inspection, model-free `/graph -generate`, and model-assisted `/graph -fill` using only the configured fixed protagonists.
- Added graph regression coverage and updated the architecture documentation with focused runtime, graph, image, and story-session flows.


### 1.1.5
- Fixed managed MLX requests so `model.chat` and `model.validator` no longer need to duplicate `backend.mlx.modelPath`; when left blank, the managed model path is now sent automatically.

### 1.1.4
- Added `/image <instruction>` for sending an image copied to the macOS or Windows desktop clipboard as a transient base64 vision input.
- Kept clipboard image data out of history, validation, derived-memory updates, and story exports; only instruction and response text are persisted.

### 1.1.3
- Added an optional managed `mlx_vlm.server` backend for local MLX models, including process startup, dynamic loopback ports, readiness checks, and lifecycle shutdown.
- Added a mlx-vlm example configuration and documented the managed MLX backend in the README and PlantUML architecture diagrams.

### 1.1.2
- Added OpenAI-compatible JSON Schema structured output for validator decisions, with `auto`, `text`, and required `json-schema` output modes.
- In automatic mode, validation falls back once to the existing tolerant plain-text parser when a backend rejects `response_format`; that capability result is cached for the remaining application session.
- Added llama.cpp managed-server examples for a 32K context, 32 context checkpoints, one server slot, CPU/batch sizing, GPU KV-cache offload, Q8_0 K/V cache, Flash Attention, and disabled reasoning.

### 1.1.1
- Enabled GraalVM shared-arena support for the JLine 4 terminal provider in native builds.

### 1.1.0
- Reorganized the single deployable application into explicit `nl.llm.storyteller.core` and `nl.llm.storyteller.cli` packages, retaining one Maven project, one runnable shaded jar, and the existing CLI behavior.
- Documented the local browser API boundary and session lifecycle design, including the accompanying API architecture diagram, while keeping HTTP implementation outside the core for now.
- Refactored validator decision parsing into focused JSON, structured-node, and tolerant-text helpers; explicit structured decisions now take precedence over incidental decision words in response text.
- Removed Maven Shade warnings by retaining one Jackson license/notice pair and filtering duplicate manifests, module descriptors, and identical license resources from the shaded jar.

### 1.0.11
- Split the terminal application into dedicated composition, terminal-controller, and renderer classes so display formatting can be unit-tested without JLine.
- Added renderer tests for word wrapping and fenced code blocks, and aligned the derived-memory queue and cache-buster tests with the Given/When/Then display-name convention.

### 1.0.10
- Replaced the three independent derived-memory executors with one shared sequential task queue so background refreshes cannot call the LLM backend concurrently.
- Added configurable periodic cache-buster requests after persisted story turns (`cacheBuster.interval=5`, `0` to disable), while undo always retains its cache-buster reset.
- Added Apple Silicon / LM Studio performance guidance with conservative long-context and memory-tuning starting points.
- Added configuration and queue-ordering test coverage and updated the architecture documentation.

### 1.0.9
- Added `Ctrl-U` / `Cmd-U` as an undo-and-retry control action that removes the last persisted turn, sends a transient reset request, and restores the previous user prompt into the input buffer for editing.
- Added `Ctrl-L` / `Cmd-L` as a local read-only shortcut that shows the last persisted user prompt and assistant reply without sending anything to the model.
- Fixed reset-only `Ctrl-W` turns so they are treated as transient control requests instead of normal story turns.
- Fixed reset-only turns to stay out of `history.json` and to skip long-term summary, recent summary, and canonical state refresh triggers.
- Added a transient request-local cache-buster token to reset-only turns as a presumed best-effort portable cache-break for LM Studio and other OpenAI-compatible backends that do not expose a standard per-request KV-cache flush or slot-selection API.
- Fixed history rollback so undoing the last turn safely clamps the summary, recent-summary, and canonical-state cursors to the shortened `history.json`.
- Added a history helper for retrieving the latest persisted turn as a user+assistant pair.
- Documented the new last-turn inspection shortcut and the transient undo/reset control flow in the README.
- Documented the transient undo/reset control flow and its non-persisted behavior in the README.

### 1.0.8
- Fixed prompt assembly for stricter LM Studio and OpenAI-compatible chat templates by sending story chat as one combined first `system` message instead of multiple separate `system` messages.
- Fixed long-term summary, recent summary, and canonical state background updates to use the same single-system-message layout, preventing LM Studio template failures on derived-memory refresh calls.

### 1.0.7
- Updated the release packaging flow to publish the runnable shaded jar as `storyteller-<version>-all.jar`, avoiding self-overlap warnings on repeated Maven package or verify runs.

### 1.0.6
- Added an optional engine-level turn-based game mode that tracks round participation outside the LLM and injects prompt penalties for illegal extra moves.
- Added persistent turn-state storage in `memory/turn-state.json` and integrated turn-rule evaluation into prompt assembly before each story turn.
- Updated the Dungeons & Dragons example configuration to demonstrate turn-based mode defaults and revised the example READMEs to use a more consistent structure.
- Updated the README and PlantUML diagrams to document the new turn-based game flow and example-mode positioning.

### 1.0.5
- Added the first `systemprompts.example/` mode examples as reusable reference configurations for alternative storyteller setups.

### 1.0.4
- Fixed validator rewrite handling so `REPLACE` responses now use the corrected text instead of falling back to the fail-closed warning message.
- Made validator parsing more tolerant for smaller or less strict models by supporting wrapped rewrite payloads in `content`, `message.content`, and full chat-completion `choices[0].message.content` envelopes.
- Added test coverage for plain-text validator rewrite payloads such as `REPLACE: ...` and `REPLACE` followed by corrected text on the next line.

### 1.0.3
- Switched terminal control commands from plain `exit` and `quit` to `/exit` and `/quit`
- Added Markdown story export commands: `/export`, `/export -intro`, `/export -clean`, and `/export -all`
- Added `StoryExportService` to export story history into Markdown files in the application working directory
- Updated the README and PlantUML diagrams to document the new command and export flow

### 1.0.2
- Added more test coverage
- Added a lightweight resilience layer for repeated LLM backend failures, with separate cooldown policies for chat, validation, and background memory refreshes

### 1.0.1
- Extracted prompt construction into dedicated builder services for chat, validation, summary, recent summary, and canonical state updates.
- Added small prompt-input records in `model` so prompt builders no longer depend on long ordered `String` parameter lists.
- Moved `ValidationOutcome` into the `model` package as a pure decision/result type.
- Simplified `DerivedMemoryManager` by removing unused prompt helper code and renaming the enablement hook to `isDisabled()` for clearer control flow.
- Tightened small parser and config cleanups, including the redundant null check in `ValidationDecisionParser` and a smaller top-level `AppConfig` constructor shape.
- Updated the README and PlantUML diagrams to match the current storyteller prompt and validation architecture.