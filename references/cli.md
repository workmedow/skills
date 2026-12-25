# CLI workflow

The operator installs the binary for this machine and signs in with a named profile for one stable Agent identity and its human-approved spaces. Browser PKCE is the default; `login --device` supports a headless machine when the server advertises device authorization (device codes stay valid for **30 minutes**). Optional `login --agent-id AGENT_ID` preselects an owned Agent on the consent page; re-authenticating an existing profile automatically hints its bound Agent, and the consent page defaults to that client's last authorized Agent and spaces. A private long-lived static Agent credential can alternatively be imported with `--token-file`; never put a token in command arguments or chat. Space profiles require **CLI 0.4.0-space-beta or newer** with profile v3 support; **CLI 0.5.0 or newer** is recommended for `workmedow refresh`, structured `doctor` diagnostics, `--min-version` compatibility checks, 30-minute device login and `--agent-id`. Updating this Skill does not update an older installed binary or an external published package. Run `workmedow doctor --min-version 0.5.0` or confirm `workmedow version` against the official download manifest before upgrading. Older binaries cannot read v3 profiles: a downgrade requires explicit reauthorization, preserving journals rather than restoring a rotated refresh secret.

### Token lifetimes & renewal policy

- **OAuth access token:** valid for **24 hours** (`expires_in: 86400`), capped at the remaining lifetime of its refresh session family.
- **OAuth refresh token:** valid for **30 days** from initial authorization (fixed session family; each refresh rotates the refresh token secret without extending the 30-day ceiling). Refresh fails if the 30-day family expires, a previous refresh token is replayed, the owner account is disabled, the Agent is disabled, or any originally granted space/project is revoked.
- **Static Agent token (`--token-file`):** created by a human owner in WorkMedow with a **1–90 day** lifetime (default 30 days) and no refresh token. To renew, issue and import a new token file or switch to OAuth.

`doctor` never refreshes an expired access token; instead it inspects both live verification and local credential state, reporting `cli_version`, `cli_compatible`, `credential_kind`, `token_expires_at`, `refresh_status` (`refreshable`, `pending_relogin_required`, or `static_no_refresh`), and a concrete `diagnosis` + `next_step` on failure (distinguishing locally expired refreshable tokens, pre-expiry revocations, network errors, and prior refresh failures). Use `workmedow refresh` to rotate an OAuth token explicitly (or `workmedow refresh --if-needed` to rotate only when expired or within 5 minutes of expiry). Normal API calls also renew an expired OAuth profile within its approved identity, spaces and scopes before reading or writing. Renewal never approves an authorization fingerprint change or a new space. If a refresh attempt cannot be confirmed due to a network or server error, `refresh_pending` blocks automatic replay so a rotated session family is not revoked; inspect `doctor` and reauthorize explicitly with `workmedow login`. Adding a project inside an approved space does not change the grant or require reauthorization.

```sh
workmedow --profile team login --space-access
workmedow --profile team doctor --min-version 0.5.0
workmedow --profile team refresh --if-needed
```

Use the operator-provided profile name. The human selects one or more spaces and scopes in OAuth, explicitly including each space's current and future projects. An empty space is a valid connection. No first project is selected automatically. Profile v3 records `workspace_ids`; its saved `project_ids` are discovery metadata, not a project ACL. `login --project PROJECT_A` optionally saves default routing within those spaces; an explicit project on a later call can override it.

Legacy v1/v2 profiles and project tokens retain their original approved project sets. They never become space grants through refresh, discovery or an added local field. To replace a legacy profile's approval, the operator explicitly uses `login --space-access` and completes new space consent with the same identity. Without that flag, the old profile is retained when a space credential is returned. `--multi-project` remains only the legacy project-mode compatibility path; it does not upgrade a project token to space access.

The default service is the official global origin. An explicit `--url`/`--region` can select another authorized environment; use another profile for a different origin, region, account, home workspace or Agent identity. Selecting another approved space is not an identity change. Access to an additional space requires explicit human reauthorization. `doctor` and the following reads do not create business objects:

```sh
workmedow --profile team api call capabilities.get --input - <<'JSON'
{}
JSON
workmedow --profile team spaces list
workmedow --profile team spaces get SPACE_ID
workmedow --profile team projects list --space SPACE_ID
```

When the requested work needs a real new project in a writable approved space, including a space with no projects:

```sh
workmedow --profile team projects create --space SPACE_ID --name "Repository name" --repository-url https://github.com/OWNER/REPOSITORY
```

`--description` and `--repository-url` are optional. Creation needs no existing project or business session. The original space connection can immediately use this project and projects created later by other space members. There is no `login --workspace` flag; space selection happens in consent, and `--space` selects directory/creation operations.

JSON arguments come from stdin or `--input /path/to/arguments.json`. Output is JSON with `data` and, for a journaled mutation, `operation_id`. Do not construct shell commands by interpolating task text. Supply JSON through a file or a quoted heredoc; keep personal content out of terminal logs when possible.

For project work, use the operation names and JSON payloads in [workflow.md](workflow.md). Supply `--project PROJECT_A` on the call or an explicit JSON `project_id` when no default route is saved. A v3 default route supplies the project when omitted and permits another currently authorized project explicitly. A legacy bound profile still rejects another project. The CLI accepts `business_session_id` and maps it to HTTP `session_id`. Each business session belongs to one project: if this conversation works in A and B, open and save separate sessions and never pass A's session to B. Save the task ID for each actual goal.

For example, save the selected operation's JSON arguments in a file, then run:

```sh
workmedow --profile team api call tasks.create --project PROJECT_A --input /path/to/create-goal.json
```

The same form invokes `tasks.get`, `tasks.update`, `tasks.progress` and `tasks.complete` with their corresponding payloads. The target must belong to an approved, currently effective space, or the legacy credential's project ceiling. `--project` routes work; it cannot grant access. There is no CLI schema subcommand: use the field contract in the workflow reference, not guessed flags. A progress response is an activity, not a new task version. CLI mutations missing a key receive one durable key before transmission; callers may supply their own stable key. Never reuse a key for changed arguments.

For local MCP, `workmedow --profile team mcp stdio` requires project tools to name `project_id` explicitly when no default is saved. Space discovery and `project_create` need no project. `mcp stdio --project PROJECT_A` fixes only that process's project routing without changing the profile or its space ACL. Do not maintain a shared mutable current project across host conversations.

## Local images and files

CLI **0.4.1-space-beta or newer** can upload a local file directly to a task. It uses the private multipart API, not a public hosting link. Select an actual file the human authorized for this task, up to 20 MiB, and use this conversation's existing project session:

```sh
workmedow --profile team artifacts upload --project PROJECT_A --task TASK_ID --session SESSION_ID --file /absolute/path/screenshot.png
```

Optional `--name screenshot.png` sets the attachment filename; `--idempotency-key KEY` supplies a stable key. The result includes the artifact ID, task, MIME type, size, SHA-256 and authenticated download URL. The CLI verifies size/digest and saves an immutable private copy in the mutation journal before sending. If the response is unknown, use the ordinary `api operations` and explicit `api recover OPERATION_ID --confirm`; recovery resends the original bytes even if the file on disk changed. Do not replace the key or upload a changed file to bypass uncertainty.

The profile-backed local stdio server advertises `artifact_upload` with `project_id`, `task_id`, `business_session_id`, `idempotency_key`, absolute `file_path` and optional `name`. A remote MCP server deliberately does not resolve local paths. When only remote MCP is available, use the installed CLI through the host's command tool, or a host-authorized authenticated multipart HTTP transport. Do not paste binary/base64 content into chat. Use `artifact_publish` only for an existing HTTPS resource.

If the terminal reports an unknown operation result or the process was killed:

```sh
workmedow --profile team api operations
workmedow --profile team api operations --project PROJECT_A
workmedow --profile team api recover OPERATION_ID --confirm
```

Operation journals are partitioned by stable identity and actual target project. Space-level creation uses a separate workspace partition. A v3 `api operations` reads both kinds of history and includes `workspace_id` or `project_id`, even for later-revoked access; `--project` filters history without a network request or credential refresh. Existing project journal identities remain unchanged after explicit profile upgrade. Changing spaces/projects must not hide an unknown result. An unknown or prepared operation blocks a new write in its partition.

Recovery is an explicit resend of the original immutable wire request with the original space/project and key. It does not resend edited input or move an A operation to B. `--project` on recovery only filters the original record; it cannot retarget it. Authorization or identity changes isolate the old operation. A server conflict requires checking the original result and current version; do not bypass isolation by using a new key.

Consuming `inbox.read/wait` calls are different: their receipt leases are non-idempotent and cannot be recovered by replay. Prefer `agent.work_queue`. If an inbox response was lost, an operator must verify the server receipt state, then use `api resolve-receipt ID --confirmed --evidence 'verified server observation'`; this only records the observation and never completes a task or bypasses an unknown task write.

`logout` revokes an OAuth family when available and removes that profile's local credentials. Imported static credentials must be revoked in WorkMedow by an authorized human. Drafts and operation journals remain isolated for recovery. Windows, macOS and Linux use the operating system's private configuration directory; no fixed path is required in the skill.

## Conversation commands (v6.1)

The same v6.1 conversation, claim and completion rules apply when the CLI talks to the server: claim before execution work, send the current delivery on `tasks.complete` or a result post, and do not poll conversations to replace a wake. New server operations include `conversations.list|get|create|members.add|read|preview|post`, `tasks.retry_attempts`, `action_requests.confirm_blocking` and `agent.deliveries.fail`.

## Prototype Engine CLI (`workmedow proto`)

All browser capture, pixel diff, repository scanning and Figma JSON conversion run locally in the CLI without loading the WorkMedow server:

```sh
# Sync codebase tokens.css or W3C DTCG JSON (including dark/custom modes) and check drift
workmedow proto drift --file web/src/tokens.css --project PROJECT_A --doc DOC_ID --fail-on-drift
workmedow proto sync-tokens --file web/src/tokens.css --project PROJECT_A --doc DOC_ID --session SESSION_ID

# Local headless Chromium/Playwright capture with DOM runtime diagnostics (<44px touch targets, overflow) & optional pixel diff
workmedow proto capture --project PROJECT_A --doc DOC_ID --all-pages --platforms ios,web --modes light,dark --out-dir ./shots --baseline-release v1.0.0 --fail-on-diagnostics

# Static React (.tsx) / SwiftUI (.swift) / Compose (.kt) scan for Code Connect suggestions
workmedow proto scan-code-connect --dir . --project PROJECT_A --doc DOC_ID

# Deterministic Figma JSON -> WorkMedow Design IR v2.0 import (+ approximation report)
workmedow proto import-figma --file export.figma.json --doc-id doc_figma --out ir.json
```

See [prototypes.md](prototypes.md) for the full Designer & Implementing Agent prototype SOP.
