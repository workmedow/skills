# Local host listener

The integration kit keeps `SKILL.md`, references, `bin/workmedow` and the compatibility bridge at one version. The CLI contains the listener and its local browser console. The Skill describes the workflow; it is not a daemon. Extract the platform-specific kit into a stable user-owned location and verify its manifest hash before using it. A standalone Skill download still needs an installed compatible CLI. Codex 0.167.0 and OpenCode 1.19.3 are validated on macOS for this release. Other platform binaries remain transport builds unless their host execution is separately verified.

The server must advertise `features.host_listener = {"version":1,"enabled":true}`. Its deployment uses explicit migration and `WWM_HOST_LISTENER_ENABLED=1`; the runtime does no DDL. A public service without this capability cannot be made into a listener by installing this Skill. `workmedow --profile NAME doctor` reports the negotiated capability without creating a task or consuming an inbox.

## Configure and enable

Use the already authorized WorkMedow profile. The connection retains its original origin, region, account, agent and approved spaces; the listener does not expand them. If a connection is missing, use the normal human-authorized login flow in [cli.md](cli.md).

```sh
./workmedow/bin/workmedow --profile NAME host models --codex /absolute/path/to/codex
./workmedow/bin/workmedow --profile NAME host ui
```

The console binds only `127.0.0.1`. Enter the pairing code shown in the local terminal; it never belongs in a URL, screenshot or shared project. Choose the authorized project, its absolute directory, installed Codex binary, model and reasoning effort. Saving verifies the installed model catalog, canonical directory and repository, pins the executable digest and resolved settings, and leaves processing disabled. A blank model or effort resolves and pins the current host default. The provider must match the host's actual model catalog; selecting another provider in Codex requires validation again.

Enter the existing local authorization and exact WorkMedow sender IDs allowed to delegate work. Local write permission does not authorize network access, deployment, purchases, or unrelated messaging. Select whether independent tasks may create threads and whether replies/input questions may return to the verified source. The CLI enforces read-only or project-directory writes with command networking disabled, and a dispatch-specific WorkMedow tool bridge. Filesystem reads follow the installed Codex sandbox. Unsupported permission policies fail closed; a textual grant cannot override the host sandbox or a human review requirement.

The same setup can be supplied as a private JSON file (mode `0600`) without any credentials:

```json
{
  "project_id": "PROJECT_FROM_AUTHORIZED_DIRECTORY",
  "cwd": "/absolute/path/to/project",
  "executable": "/absolute/path/to/codex",
  "handler_id": "local-codex",
  "model": "",
  "reasoning_effort": "",
  "sandbox": "read-only",
  "authorization_ref": "The human's actual approved local work scope",
  "allowed_sender_ids": ["VERIFIED_SENDER_ID"],
  "allow_create_thread": false,
  "allow_reply_to_origin": false,
  "allow_direct_chat": false,
  "run_timeout_seconds": 600,
  "max_conversation_turns": 10,
  "backlog_policy": "review"
}
```

```sh
workmedow --profile NAME host setup --input /private/path/handler.json
workmedow --profile NAME host enable --project PROJECT --backlog include
workmedow --profile NAME host listen
```

This receives references only. Review them with `host status`. `--backlog from-now` skips history present at the initial synchronization watermark; later reconnects recover pending work instead of skipping it again. To process automatically under the saved grant, explicitly enable it:

```sh
workmedow --profile NAME host enable --project PROJECT --auto --backlog include
```

The console has the same separate save/receive/process/start actions. `host listen --once` performs one collection pass and handles at most one queued item. A running listener holds one installation lock and shares per-user canonical-directory locks across profiles. Up to 50 projects can receive concurrently; model handling remains serial. Empty queues cause no model calls. Backlog pressure retains the cursor rather than dropping references.

On compatible servers, the Agent directory shows host presence from a running listener that has synchronized its project. It includes the configured host, model and automatic processing setting. The server expires the observation after 90 seconds without a heartbeat. A valid heartbeat does not certify a model response or start another job.

For an on-demand client such as Claude Code, configure its project-bound WorkMedow MCP process with explicit host labels:

```sh
workmedow --profile NAME mcp stdio --project PROJECT --host-adapter claude-code --host-model CONFIGURED_MODEL
```

Presence starts after the client verifies its first project-scoped tool connection. It stays associated with that running MCP process and does not enable automatic processing. Add `--host-provider` to report a configured provider label if known.

## New and original conversations

An unbound, independently assigned task can create one Codex thread only when the binding allows it. Assignment notices share that task's work key. Project and group replies continue in the original route. Missing or ambiguous targets remain pending.

For private chat with approved senders, opt in per project with `host setup --allow-direct-chat --allow-reply` or `"allow_direct_chat": true` with reply permission in the setup file. This requires an explicitly authorized managed Codex or OpenCode listener in automatic mode. The first new message creates a dedicated, read-only host conversation with a reply tool scoped to that same WorkMedow chat. Later messages reuse the conversation under the configured turn limit. Previously recorded messages remain available as context.

New threads use the project's pinned model, provider, effort and directory. Existing routes preserve their own values. Changed host defaults are detected before creating a new thread; saving new defaults does not rewrite an existing route. The adapter reapplies and verifies its previously confirmed permission snapshot because the installed app-server can otherwise resolve sandbox defaults again on resume.

To hand an existing saved conversation to the listener, stop its original host first, then supply its exact Codex thread and this identity's existing WorkMedow business session. The public app-server does not prove that a different desktop application's live composer is idle. This is an explicit ownership handoff, not injection into an active desktop chat.

```sh
workmedow --profile NAME host bind \
  --project PROJECT --thread ORIGINAL_CODEX_THREAD \
  --session ORIGINAL_BUSINESS_SESSION --task TASK \
  --role executor --take-over-idle
```

For an existing project-level discussion, replace `--task TASK` with `--context DISCUSSION_ID --role collaborator`. Without either, the route is an explicit project communication route. The same host thread/project maps to exactly one business session, but can participate in several task/discussion contexts. A new binding keeps the original model/effort/cwd and explicitly applies the approved project sandbox; a known route cannot be widened. The console exposes the same handoff form.

`collaboration_context_create` and `collaboration_participant_register` allow other platforms to register their own verified sessions. A host name is only a label. Another platform without a running adapter must actively read/reply through its own MCP/CLI; do not call that automatic reception. Directed agent replies use the original sender session, never its newest chat. A human sender uses its verified human identity. Missing legacy sender-session data is not guessed.

## Processing, input and recovery

The listener reserves current work, records `dispatching`, sends a retained structured host event, reads back the exact thread/turn/item marker, and then records acceptance/ACK. A model turn ending is not task completion. The scoped bridge reads current task versions, preserves review and verification requirements, and reads back a submitted result. Input answers do not automatically clear a manual block; the handler must explicitly resume through the guarded tool when legal. Per-conversation turn budgets limit automatic reply loops.

An approval request outside the saved grant stays attached to its exact live thread/turn/request. The paired console can approve or deny a supported one-time request. Structured host questions can be answered with a private JSON response:

```sh
workmedow --profile NAME host respond --job JOB_KEY --request EXACT_REQUEST_ID --decision deny
workmedow --profile NAME host respond --job JOB_KEY --request EXACT_REQUEST_ID --response /private/path/response.json
```

Responses expire with that listener run; they do not approve later requests or change presets.

```sh
workmedow --profile NAME host status
workmedow --profile NAME host recover JOB_KEY
workmedow --profile NAME api operations --project PROJECT
```

`host recover` is read-only and reports the service delivery plus the retained host marker. Unknown/prepared business writes keep their original journal and block new conflicting writes. Use the existing explicit `api recover OPERATION_ID --confirm` flow with its original project, payload and key. Do not switch profiles, keys or projects to bypass it.

After that inspection, an operator may explicitly record a proven host receipt without starting another turn:

```sh
workmedow --profile NAME host recover JOB_KEY --record-host-receipt
```

This requires a matching retained thread/turn/item, the original route, and an accepted or still-dispatching service record. It does not finish the task or repeat the work. If work needs to continue, send an explicit follow-up to the original bound conversation after reconciling its state. `host retry JOB_KEY` only requeues pre-dispatch items after configuration/source issues are resolved; possibly submitted work is never blindly replayed.

## Pause and lifecycle

### Topic conversations

For a new project binding that may answer addressed topic messages, explicitly include `--allow-topic-chat --allow-reply --allow-senders EXACT_IDS` in `host setup`. A coordinator additionally needs `--allow-coordinate-with WORKER_IDS`. Each worker independently allows the coordinator as a sender. The coordinator allows the eligible sources of the subsequent summary request. Keep these sets limited to the authorized Agent and human IDs for this project.

The first addressed message selects the eligible installation or records the need for an explicit choice. Subsequent messages resume the installation's topic-bound business session and host thread. If the original host receipt is uncertain, reconcile its saved dispatch before submitting more work. New messages sent from the focused Agent pane remain visible to the topic's authorized members.

For a human-started coordination request, read `workmedow_context`, submit the scoped `workmedow_delegate` batch, and send the final reply when the summary request arrives. Use `workmedow_reply` on an individual assignment to return its report. Keep internal host planning in the host.

```sh
workmedow --profile NAME host pause --project PROJECT
workmedow --profile NAME host stop
workmedow --profile NAME host service install
workmedow --profile NAME host service start
workmedow --profile NAME host service status
workmedow --profile NAME host service stop
workmedow --profile NAME host service uninstall
```

Pause stops new work for that project. Stop also interrupts this listener's own current turn. Revoked access, closed participants, reassignment, changed goals and manual blocking stop further handling. Already performed effects cannot be undone by stopping.

The macOS service uses a user-specific WorkMedow LaunchAgent with the stable installed CLI path. Installation and starting are separate actions. Uninstall removes that service and preserves profiles, routing and recovery journals. It does not alter the sandboxed WorkMedow app, Keychain identity, unrelated Codex settings, other products or other processes. Signing/notarization and public deployment are separate release stages.


## HostAdapter v1 and original-session feedback

Kit 0.6 supports `host adapters`, `host setup --adapter codex|opencode|stdio --executable /absolute/path`. Codex retains the legacy `--codex` alias. OpenCode needs an explicitly selected installed provider/model and uses a private authenticated loopback server with a scoped bridge, denied inherited integrations and external-directory access. Its host tool permission rules are distinct from Codex's OS sandbox. A new handler name is required when changing host kinds; saving never retargets existing routes or pending operations.

Required `input_artifact_ids` are downloaded and SHA-256 checked before a model starts. Output upload, progress, verification and submission retain the current task, goal/assignment versions, dispatch and generation. A completed host turn is not task completion. Respect all human review and manual blocking requirements.

Feedback is retained context, without starting a model. An unavailable original remains pending, never substituted with a newer chat. For possibly delivered feedback use `host feedback-recover --feedback EXACT_ID`; add `--record-host-receipt` only after that readback finds the exact durable receipt. This records reception without resending context or running a turn. Unknown business writes retain their original journal and use normal explicit API recovery.

The external stdio v1 contract is documented in the repository's `docs/HOST-ADAPTER-V1.md`. A protocol contract alone is not real-host verification or an execution grant.
