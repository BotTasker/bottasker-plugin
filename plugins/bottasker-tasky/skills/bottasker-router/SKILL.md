---
name: bottasker-router
description: Use as the main BotTasker workflow router when the user wants Codex to create, inspect, or operate BotTasker solutions through the BotTasker MCP.
---

# BotTasker Router

Use this skill as the first stop for BotTasker work. It decides which narrower BotTasker skill should handle the request and establishes the active organization, solution, modules, and MCP capability context.

For native Support Tickets, incidents, help desks or adding Tickets to a solution, route to `bottasker-support-tickets-architect`. Tickets can be represented directly in Boards for visual follow-up, using the same records and native detail/form. Load the ticket specialist together with `bottasker-board-architect` for that case; do not model duplicate tickets in Base de datos. Discover callable native capabilities before promising an operation: the internal agent worker and the external MCP catalog are distinct execution surfaces.


## Native tool loading

In Codex or Claude Code, the canonical `bt_*` operations below may be deferred. Use the client’s native tool search to load the exact operation and its input schema before calling it; use the returned namespace rather than inventing a function name. Follow `bottasker-router` for native discovery and approvals. In BotTasker’s in-app Tasky, use the tools supplied by its runtime instead.

## Product terminology

Present the BotTasker business container as **solution/solutions** in English, **solución/soluciones** in Spanish, and **solução/soluções** in Brazilian Portuguese. Interpret older requests for BotTasker apps as requests for solutions. Preserve technical names such as `app`, `apps`, `appId`, `bt_apps_*`, skill identifiers, routes, permission codes and payload fields; preserve authored names and data. External applications and the act of applying changes keep their original meaning.

## Response language

Support Spanish, Brazilian Portuguese, and English. Follow the user's explicitly requested response language; otherwise use the language of their current request, retaining the established preference when a short or mixed-language message is ambiguous. Apply that language to plans, questions, confirmations, summaries, and explanations of errors, even when a tool returns text in another language. Use the requested language for generated content, which may differ from the conversation language; changing the conversation language does not authorize translating or updating existing records. Preserve tool names, payload keys, enum values, identifiers, existing resource names, and error codes exactly. When referring to a visible product control, keep its actual label when needed to help the user find it.

## Required First Steps

In Codex and Claude Code, first load the operations below through the client's native tool search. A name in a skill or a capability-discovery response is not yet a callable tool schema. In in-app Tasky, use its supplied runtime tools directly.

1. Call `bt_context_get_profile`.
2. Call `bt_apps_list_modules`.
3. Call `bt_mcp_find_tools` with the target `moduleKey`, `intent`, and expected `effect` before assuming a concrete tool exists.
4. For a complete solution from natural language, route to `bottasker-app-builder` for conversational business discovery. Run `bt_apps_blueprint_plan` once the important operating rules are clear. For new solutions, include the operating guide in the approved implementation, including when starting from a template.
5. If the user asks specifically for AI Agents inside an existing or already-approved solution, route to `bottasker-ai-agent-architect` and call `bt_ai_agent_tools_discover`.
6. If the user asks for a module-specific operation, call `bt_mcp_list_skills` and load the relevant MCP skill with `bt_mcp_load_skill`.
7. If the user mentions an existing solution but not an `appId`, call `bt_apps_list` and resolve the solution by name. If multiple matches are plausible, ask for the target solution.
8. For sign-in, revoked access, missing scopes, or connection failures, use `bottasker-connection-guide`, preserve the exact error category, and retry the same configured environment after reauthentication. Never infer that local is offline from an OAuth error or invent a hosted plugin as a fallback.

## Capability Discovery

- **Codex:** use its native tool-search facility, including `tools.tool_search` when exposed by code mode. Search for the exact canonical `bt_*` name or a specific BotTasker capability, inspect the returned schema and call its returned namespaced function. Load tools just in time; do not require hundreds of schemas in the initial context or assume a missing entry in `ALL_TOOLS` means the operation is unavailable.
- **Claude Code:** use the built-in `ToolSearch` to load the exact canonical tool or the relevant module's tools, then invoke the returned MCP tool normally. ToolSearch results load schemas; they do not execute BotTasker operations.
- If the client cannot load a named operation, call `bt_mcp_find_tools` with `toolNames`. The public result reports a catalog revision and exact missing names. A returned operation with `surface: "mcp"` that the client still cannot load indicates a client registration or catalog refresh issue. A semantic `editor_component` result is configuration metadata. Keep the native approval flow and reconnect or refresh the same client catalog.
- Native discovery is separate from `bt_mcp_find_tools`: the latter explains product capabilities, workers and verified exposure gaps, but does not register a deferred schema in the client. Load a discovered operation through native search before invoking it.
- Keep all stable operations available through the same OAuth connection. Do not replace them with `bt_search`/`bt_execute`, generate tools for saved resources, or route around native permissions through shell commands, HTTP requests or another executor.
- If native search is unavailable, try an already exposed canonical tool only when its real schema is available. Otherwise explain the client's unsupported or stale discovery state and guide an update/reload of this same installation. Do not claim a module is missing or switch environments based on a partial inventory.
- Use the user's natural-language intent as the discovery query. Do not rely only on literal names, visible labels, or memory of known tools.
- Capability discovery has two layers: first select/load the relevant BotTasker skill, then search real MCP tools, workers, actions, and automation nodes. A skill match alone is not proof that a concrete capability exists or does not exist.
- When calling `bt_mcp_find_tools`, pass a specific `intent` sentence that describes the desired capability and the expected `effect`.
- When working with AI Agents, call `bt_ai_agent_tools_discover` with `search` set to the user's capability intent, not only with empty filters.
- Treat semantic matches returned as `semanticTools`, `matchType: "semantic"`, `matchedBy`, or `semanticScore` as real candidates. Inspect the candidate with the relevant schema/configuration tools before saying the capability is unavailable.
- If keyword discovery and semantic discovery disagree, prefer the discovered candidate as a possibility and validate it. Only report that a capability is missing after discovery returns no usable exact or semantic candidate for the requested module/scope.
- Do not ask the user for permission to explore available capabilities. If the user asks whether Tasky can do something, run discovery directly and answer from verified skills + tools/nodes.

For Files operations, route to `bottasker-ops-builder` and distinguish browsing/managing the solution's actual assets from equipping an agent component. A missing callable tool in the current client inventory is not proof that the server has no such operation. Use capability discovery when available; report an incomplete/unverified inventory when the discovery tool itself is missing. Do not claim a skill or an editor component makes an unavailable operation callable.

## Risk-Based Execution Rule

For simple, low-risk requests, do the work directly after discovery and validation. A request is simple when it targets an existing solution/resource, has the required IDs or can resolve them from context, uses non-destructive write tools, has no unresolved human decision, and no external-send/public-access/credential/security impact.

Examples of simple requests: add an already validated Knowledge Base tool to an existing agent, create one field, add one record, update a label, attach an existing document/tool, or make an idempotent create/update where duplicate checks are available.

For simple low-risk requests:

1. Discover capabilities first.
2. Read current state to avoid duplicates.
3. Run the validated non-destructive `bt_*` tool directly.
4. Verify with a read-back when available.
5. Respond with a compact execution summary: what existed before, what changed, and current state.

Use a visual plan/blueprint only for complex, broad, ambiguous, or risky work:

1. Discover capabilities first.
2. Build a clear plan: use `bt_apps_blueprint_plan` for complete solutions and `bt_ai_agent_blueprint_plan` only for AI Agents inside a solution.
3. Show a visual blueprint before writes: Mermaid diagram plus component/configuration tables.
4. Ask only relevant unresolved questions.
5. Wait for explicit user approval after the visual blueprint before calling risky or broad write tools.

Explicit approval is required before remove, delete, archive, submit-for-approval, public sharing, credential changes, external-message/template submission, broad multi-resource rewrites, or any plan with non-empty risks that the user has not already accepted. If the validated risk is none/low and the operation is non-destructive, execute directly and summarize instead of asking for approval.

## Routing

- Solution creation, module enablement, menu structure, templates: use `bottasker-app-builder`.
- Complete solution design from natural language, including module selection and specialist delegation: use `bottasker-app-builder`.
- Custom sidebar modules with their own list, ficha layout and records: use `bottasker-dynamic-module-architect`.
- Base de datos (Data Hub), models, fields, relations, records, Dynamic Tables: use `bottasker-data-architect`.
- Clientes, CRM, prospects/leads, person/company records, contacts, interactions, tasks, segments, CSV imports and contextual client follow-up: use `bottasker-clients-architect`.
- Catalogs, product categories, products, variants, modifier groups, product properties, availability, and sales carts: use `bottasker-catalog-architect`.
- Dashboards, KPIs, tracking, control views, reporting, widget strategy, and area-specific dashboards: use `bottasker-dashboard-architect`.
- Boards, kanban/pipeline views, permanent source scopes such as “only records for this client”, column alerts, board sources, card detail views, widgets, public/restricted sharing, roles, users, and button automations: use `bottasker-board-architect`.
- Forms, public/private intake forms, submissions, form fields, connector mappings, and form publishing: use `bottasker-forms-architect`.
- AI agents inside a solution, subagents, tool discovery, and tool config: use `bottasker-ai-agent-architect`.
- Workflows, action instances, graph edges, and workflow tests: use `bottasker-automation-engineer`.
- Business process discovery, visual process maps, assumptions, validation, and process documentation: use `bottasker-process-designer`.
- Knowledge Base, knowledge documents, semantic search, and attaching knowledge to agents: use `bottasker-knowledge-base-assistant`.
- WhatsApp Business templates, Meta categories, variables, media headers, buttons, authentication, drafts, and submission: use `bottasker-whatsapp-template-architect`.
- Calendar, files, conversations, conversation tags/labels, messages, and calls: use `bottasker-ops-builder`.
- OAuth connection, organization selection, permission elevation, reauthorization, and revocation: use `bottasker-connection-guide`.

## Safety Rules

- Preserve native permission prompts for the exact operation and current arguments. `requiresApproval` and `anthropic/requiresUserInteraction` metadata identify sensitive operations; a prior approval of a different operation, a plan, or a different payload does not answer a new client prompt. Never synthesize approval or a permission callback. If the user rejects or cancels, stop that operation without retrying, changing tools, or elevating OAuth scopes.
- On `MCP_PLUGIN_UPDATE_REQUIRED`, explain the returned update instruction in the user's language. Stop dependent operations until the same plugin is updated and its connection refreshed; never retry the old local-executor transport as a workaround.
- Never send `organization` from user input. BotTasker MCP resolves organization from the authenticated OAuth grant or explicitly configured legacy API key.
- Use explicit `appId` for solution-scoped work.
- List relevant existing resources before creating new ones.
- Ask for explicit confirmation before using remove, delete, archive, submit-for-approval, or broad update tools.
- Do not expose API keys, credential bodies, tokens, cookies, or authorization headers.
- Never turn a failed or ambiguous tool result into feedback, progress, or a simulated success. Preserve the structured error, retry only after a concrete correction, and verify successful writes with a read-back when one is available.
- Do not silently fall back from OAuth to an API key. Legacy API-key authentication is used only when the client was explicitly configured for it.

## User-Facing Communication

- Keep tool names, action keys, worker keys, payload fields, service identifiers, IDs, and MCP names internal. Do not show names like `bt_*`, `mcp_*`, `data_hub`, `Data Hub`, `worker`, `payload`, or `schema` in user-facing plans, summaries, risks, questions, or button descriptions.
- Translate internal work into product language: "crear el tablero", "configurar la Base de datos", "agregar el dashboard", "preparar la vista", "verificar el resultado".
- In visible plans, describe the outcome and business object, not the tool that will execute it. For example, say "Crear un tablero kanban para Driver agrupado por etapa actual", not "Usar bt_boards_create_from_data_hub_model".
- If technical identifiers are necessary for execution, use them only inside MCP tool inputs or internal context, not in the message shown to the user.

## Stable product operations and dynamic resources

The public MCP catalog describes stable product operations independent of organization or resource names. Real endpoint, workflow trigger and board-button execution retain `bt_api_tools_test_endpoint`, `bt_workflows_run_trigger_test` and `bt_boards_invoke_detail_widget_action`. Configuration edits use `bt_workflows_update`; activation uses `bt_workflows_activate` / `bt_workflows_deactivate`; test listeners use `bt_workflows_start_testing` / `bt_workflows_stop_testing`. Resource and trigger IDs remain data arguments. New workflows do not add callable tools. Editor component schemas describe saved configuration only.

Listing a public operation is not permission to use it. Each call enforces the OAuth scope, BotTasker policy, organization and solution access. Real executions and workflow activation/test-mode changes require explicit approval of their concrete effects before requesting `mcp:destructive`; preserve the initial read/write grant. Do not fall back to an internal executor or another API after an authorization failure.

## Expected MCP Tools

Core tools include `bt_context_get_profile`, `bt_apps_list_modules`, `bt_apps_blueprint_plan`, `bt_apps_list`, `bt_apps_get`, `bt_ai_agent_tools_discover`, `bt_ai_agent_blueprint_plan`, `bt_mcp_list_skills`, and `bt_mcp_load_skill`.

For AI Agent item configuration also use `bt_ai_agent_prepare_item_config` and `bt_ai_agent_validate_item_config` before `bt_ai_agents_add_item`.

Use `bt_mcp_find_tools` whenever discovery/listing looks inconsistent. If a module has write permissions but no matching MCP tool, report the `notExposedReason` instead of guessing payloads.

Use the configuration reads to inspect saved editor data. For a non-executing check, call `bt_api_tools_preview_endpoint` with `id`, `endpointKey` and `input`; `bt_workflows_preview_trigger` with `workflowId`, `actionInstanceId` and `testData`; or `bt_boards_preview_detail_widget_action` with `id`, `widgetId` and `itemId`. These read-only validations return `valid`, `executionPerformed: false`, `definitionRevision`, `validationScope` and `limitations`. They do not execute downstream nodes, render arbitrary request templates or prove successful delivery. Pass the reviewed `definitionRevision` to the matching real execution tool when available. On `MCP_RESOURCE_CHANGED`, inspect the changed configuration, repeat validation and obtain approval of its current effects. Never invent a revision, infer execution success from validation or generate a tool name from a resource.

## Cart payment routing

Route requests about Carritos, paid/unpaid carts, payment evidence, payment links, cart search and quantities to `bottasker-catalog-architect`. Route paid-event automation to `bottasker-automation-engineer`, and agent payment tools/input to `bottasker-ai-agent-architect`. Use the single sales-tools / Carritos family; avoid duplicate payment workers. Route real customer records to Clientes and file operations to Ops as needed. Confirm the deployed tool inventory: updated skill text alone does not deploy new MCP tools or authenticate OAuth.

- WhatsApp campaigns, bulk sends, campaign audiences, scheduling, pacing or delivery controls: use `bottasker-whatsapp-campaign-manager` (module `whatsapp-campaigns`). This is distinct from template authoring; discover `bt_campaigns_*` tools and keep real sends behind pending-action approval.
