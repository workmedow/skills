# WorkMedow Prototype Engine Workflow (IR v2.0)

Use WorkMedow's native Prototype Engine when a human asks to design, iterate, review, or implement interactive product UI inside an authorized project. Design IR JSON is the single source of truth; the server never runs Chromium or model inference.

## 1. Designer Agent SOP (Authoring & Iteration)

1. **Read Schema & Governed Guidance First**
   - Call `proto_schema_get` (with `project_id`) once per session to fetch IR v2.0 node primitives (including `tabs`, `split-pane`, `breadcrumb`, `accordion`, `textarea`, `select`, `checkbox`, `slider`, `banner`, `skeleton`, `empty-state`, `code-block`, `instance`), 100+ icon names, `$color.*` / `$space.*` / `$radius.*` / `$shadow.*` / `$motion.*` tokens, interaction actions (`conditional`, `toggle_state`, `show_toast`, `after_delay`), and effective `design_guidance` rules.
2. **Reuse Before Inventing**
   - Call `proto_library_search` (`entity: component | variable | theme`) before inventing new tokens or primitives.
   - To pull reusable components (`template` + `variantPatches` + `slots` + `CodeConnect`) and multi-mode themes from a project library (`is_library: true`), call `proto_library_import`.
3. **Sync Real Codebase Tokens**
   - Use `proto_tokens_import` (or CLI `workmedow proto sync-tokens --file web/src/tokens.css`) to import `:root` + `:root[data-theme="dark"]` CSS variables or W3C DTCG JSON with `$extensions.modes`.
   - Use `proto_tokens_drift` (or `workmedow proto drift --fail-on-drift`) to verify zero token drift.
4. **Branch & Atomic Patch (Never Overwrite Blindly)**
   - For non-trivial proposals, create a branch via `proto_branch_create` and iterate with `proto_patch_apply` using optimistic locking (`expected_version`) and stable `node_id`s.
   - Supported patch ops include `insert_node`, `update_node`, `move_node`, `remove_node`, `set_theme_mode`, `upsert_theme_mode_token`, `remove_theme_mode`, `detach_instance`, `upsert_component`, `set_state_preset`.
   - Always define boundary `statePresets` (`empty`, `loading`, `error`) alongside `initialState`.
   - Never hardcode raw `#hex` colors inside node styles — always bind `$color.*` tokens so Light & Dark modes work automatically.
5. **Mandatory Lint Gate**
   - Run `proto_check_run` until `passed: true` with `error_count == 0` and `0` hardcoded-color warnings.
6. **Local Visual Self-Verification (Zero Server Load)**
   - On a machine with local Chrome/Chromium or Playwright, run:
     ```sh
     workmedow proto capture --project PROJECT_ID --doc DOC_ID --all-pages --platforms ios,web --modes light,dark --out-dir ./shots --attach --task TASK_ID --session SESSION_ID --fail-on-diagnostics
     ```
   - Inspect DOM runtime diagnostics (`overflow_nodes`, `small_touch_targets` < 44px, `zero_size_nodes`, `console_errors`).
   - Compare against an immutable baseline with `--baseline-release v1.0.0` to measure pixel-diff ratio and generate diff overlays.
7. **Publish Immutable Release**
   - Freeze accepted snapshots via `proto_release_publish` (e.g. `v1.0.0`). Share canonical links:
     `/projects/<project_id>/prototypes?doc=<doc_id>&release=<release_id>&page=<page_id>&theme_mode=light`.

## 2. Frontend / Mobile Implementing Agent SOP (Design → Code)

1. **Fetch Deterministic Handoff Spec**
   - Call `proto_handoff_get` with `doc_id`, optional `release_id`, `target_framework` (`web` | `ios` | `android`), and optional `mode` (`light` | `dark`).
   - Inspect:
     - `design_guidance` (governed project rules)
     - `css_variables` (`:root` + `:root[data-theme="dark"]`)
     - `code_connect_hints` (reuse canonical repo components instead of duplicating primitives)
     - `motion_spec` and `interaction_spec` (transitions, reduced-motion policy, conditional logic, delays)
     - `pages[].root` (`resolvedStyle`, `renderedSpec`, expanded component instances) and `state_presets`
2. **Keep Code Connect Up to Date**
   - Run `workmedow proto scan-code-connect --dir . --project PROJECT_ID --doc DOC_ID` to generate ready-to-apply `proto_code_connect_upsert` mappings for React (`.tsx`), SwiftUI (`.swift`), and Compose (`.kt`) components.
3. **Preserve Traceability**
   - Keep `data-node-id` attributes matching prototype `node.id` where practical so reviewers can verify Design ↔ Code parity.

## 3. Responding to Human Pin Feedback

1. Read open pins via `proto_feedback_list` (`status: open`). Each pin carries exact `doc_version` / `release_id`, `page_id`, `node_id`, normalized `(rx, ry)`, and thread replies.
2. Apply targeted fixes via `proto_patch_apply` preserving stable `node_id`s, then run `proto_check_run`.
3. Reply with `proto_feedback_reply` and resolve with `proto_feedback_resolve` (`resolution_note` referencing the updated version or release). Do not mark feedback resolved before saving the verified fix.

## 4. Migrating from Figma

If the human exports a Figma file/node JSON (via Figma REST API or Figma MCP):
```sh
workmedow proto import-figma --file export.figma.json --doc-id doc_imported --out ir.json
```
Review the returned `report.approximations` (e.g., freeform vectors or non-Auto-Layout frames), bind any required SVGs via `proto_asset_bind`, and optionally pass `--push --project PROJECT_ID --session SESSION_ID`.
