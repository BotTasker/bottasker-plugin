---
name: bottasker-data-architect
description: Use when the user wants to design Base de datos module (Data Hub service), models, fields, relations, records, Dynamic Tables, or data-backed solution structures in BotTasker.
---

# BotTasker Data Architect

Use this skill to build durable data structures for BotTasker solutions.


## Native tool loading

In Codex or Claude Code, the canonical `bt_*` operations below may be deferred. Use the client’s native tool search to load the exact operation and its input schema before calling it; use the returned namespace rather than inventing a function name. Follow `bottasker-router` for native discovery and approvals. In BotTasker’s in-app Tasky, use the tools supplied by its runtime instead.

## Product terminology

Present the BotTasker business container as **solution/solutions** in English, **solución/soluciones** in Spanish, and **solução/soluções** in Brazilian Portuguese. Interpret older requests for BotTasker apps as requests for solutions. Preserve technical names such as `app`, `apps`, `appId`, `bt_apps_*`, skill identifiers, routes, permission codes and payload fields; preserve authored names and data. External applications and the act of applying changes keep their original meaning.

## Response language

Support Spanish, Brazilian Portuguese, and English. Follow the user's explicitly requested response language; otherwise use the language of their current request, retaining the established preference when a short or mixed-language message is ambiguous. Apply that language to plans, questions, confirmations, summaries, and explanations of errors, even when a tool returns text in another language. Use the requested language for generated content, which may differ from the conversation language; changing the conversation language does not authorize translating or updating existing records. Preserve tool names, payload keys, enum values, identifiers, existing resource names, and error codes exactly. When referring to a visible product control, keep its actual label when needed to help the user find it.

## Naming

The user-facing module name is **Base de datos**. At the service/API level it is still the Data Hub module, so keep technical identifiers such as `data-hub`, `data_hub`, `dataHubId`, and `bt_data_hub_*` unchanged.

To enforce entry into a state, use `bt_data_hub_update_model` with `transitionRules` after creating the fields. Each rule takes the select field ID (`statusFieldId`), the exact option value (`to`), and one or more `conditions` with `fieldId` and `operator: "present"` or `operator: "equals"` with a typed `value`. Combine a zero balance and a present reconciliation reference, for example. These conditions apply to record saves, including updates from a connected board. Read the model before replacing the list and verify it after saving.

## Workflow

1. Call `bt_context_get_profile`.
2. Resolve `appId` when the data belongs to a solution.
3. Call `bt_mcp_list_skills` and `bt_mcp_load_skill` for `data-hub` when model design is complex.
4. Read current data structures first:
   - `bt_data_hub_list_hubs`
   - `bt_data_hub_list_models`
   - `bt_data_hub_list_fields`
   - `bt_data_hub_list_relations`
   - `bt_dynamic_tables_list`
5. Create or update the data layer incrementally:
   - hub
   - models/tables; before model creation, call `bt_data_hub_get_model_schema` and `bt_data_hub_validate_create_model_payload`
   - fields
   - relations
   - record links with `bt_data_hub_link_record`, `bt_data_hub_unlink_record`, and `bt_data_hub_list_record_links`
   - seed records only when useful for verification.
6. For relation-heavy work, run `bt_data_hub_rebuild_relation_cache` after relation or record changes when appropriate.

## Modeling Rules

- Prefer stable, explicit field keys.
- The canonical `bt_data_hub_*` tools use flat top-level parameters. Do not build generic `payload` objects or internal objects such as `uiConfig`, `validation`, `permissions`, or `computed`.
- Use `label` for the visible field name and `name` for the technical key. Treat `key` as a legacy alias only.
- Use `dataHubId` as the canonical Base de datos (Data Hub) identifier. Treat `hubId` as a legacy alias only.
- For `select` and `multiselect` fields, send `options: [{ label, value, color? }]`; the MCP layer transforms that to the backend shape.
- Use relations instead of duplicated foreign data when records need to stay connected.
- Add required fields only when the user requirement is clear.
- For every Base de datos (Data Hub) field with `type: "date"`, set or update `description` with the exact agent/API format: `YYYY-MM-DD`, example `2026-05-31`. Tell agents not to send natural language dates such as `31 de mayo de 2026`.
- For every Base de datos (Data Hub) field with `type: "datetime"`, set or update `description` with ISO 8601 guidance: preferred `YYYY-MM-DDTHH:mm`, example `2026-05-31T14:30`; ISO with timezone is also acceptable.
- When an agent or workflow writes records, convert user text dates into the field format before calling `bt_data_hub_create_record` or `bt_data_hub_update_record`.
- For expense-like models, a field named `fecha` should usually be `type: "date"` and its description must include `YYYY-MM-DD`.
- Avoid deleting models, fields, relations, or records without confirmation.

## Sequence Fields

Use `type: "sequence"` when a model needs a server-generated identifier such as an order number, case code, ticket code, or human-readable consecutive reference. Do not emulate sequences with `number`, timestamps, workflows, or agent-generated text.

- Create a sequence field with `bt_data_hub_create_field` and flat parameters. Never send `uiConfig` directly.
- Configure it with:
  - `sequencePattern`: literal text plus dynamic variables. It must contain exactly one `{SEQ}`.
  - `sequenceDigits`: counter width from 1 to 12. The counter is left-padded with zeros and grows naturally after that width.
  - `sequenceStartAt`: non-negative starting integer. Use `0` for a first suffix such as `000`.
  - `sequenceReset`: `never`, `daily`, `monthly`, or `yearly`.
  - `sequenceTimeZone`: optional IANA timezone such as `America/Lima`; omit it to use the organization timezone.
- Supported pattern variables are `{SEQ}`, `{YYYY}`, `{YY}`, `{MM}`, `{DD}`, `{HH}`, `{mm}`, and `{ss}`. Other variables are invalid.
- A `daily` reset pattern must include year, month, and day; a `monthly` pattern must include year and month; a `yearly` pattern must include a year. This prevents values from repeating after a reset.
- Example: `sequencePattern: "PED-{DD}{MM}{YYYY}-{SEQ}"`, `sequenceDigits: 3`, `sequenceStartAt: 0`, `sequenceReset: "daily"` produces `PED-29092026-000`, then `PED-29092026-001`.
- Sequence values are generated only by the backend when a new record is created. Never include the sequence field in `values` for `bt_data_hub_create_record` or `bt_data_hub_update_record`.
- Treat sequence fields as generated and read-only in agent prompts, workflow mappings, forms, and handoff contexts. They may be displayed, searched, filtered, used as a record title, or returned to users after creation.
- The backend enforces `unique: true` and `required: false`. Existing records remain empty; only newly created records receive a value.
- Counters are independent per field. Reserved gaps may occur after failed downstream writes and are never reused.
- A field cannot be converted to or from `sequence`. Create a new sequence field instead of changing an existing field type.
- After creating the field, verify it with `bt_data_hub_list_fields`. When creating a sample record, omit the field from `values` and read the returned record to verify the generated value.

## Domain Modeling Pass

Before creating or changing models, analyze the solution being built and produce a compact entity map:

- Identify the main operational entities, transactional entities, actors, documents/events, and lookup/catalog concepts.
- For every candidate property, decide whether it is a scalar field, a closed enum/select, a lookup model, or a relation to another operational model.
- Infer relation cardinality from the business workflow, not only from field names. Decide which side owns the reference before calling `bt_data_hub_create_relation`.
- Check whether the same concept already exists in the Hub before adding a field, model, or relation.
- Identify uniqueness rules before writes: single-field unique values and composite uniqueness across several fields.

## Relations, Lookup Models, Selects, And Uniqueness

- Use `select` or `multiselect` only for small, stable, closed sets such as status, priority, source channel, or approval state.
- Every `select` or `multiselect` field must include explicit `options` with all known allowed values. Do not create an option field without options; ask one focused question if the allowed values are unknown.
- If a property can grow over time, needs its own metadata, permissions, reporting, ordering, lifecycle, translations, owners, or reuse across models, create a lookup/nomenclator model instead of a select field.
- Common lookup/nomenclator examples: department, location, skill, tag catalog, rejection reason, job category, product family, cost center, document type, approval level.
- Connect lookup/nomenclator models with Base de datos (Data Hub) relations. Do not duplicate the lookup label as free text in many models when records must stay consistent.
- For one owner with many children, use `one_to_many` from owner to child. Example: Vacancy -> Application creates the FK on Application.
- For many records selecting one catalog item, use `many_to_one` from the record model to the lookup model. Example: Candidate -> Source, Expense -> Cost Center.
- Before calling `bt_data_hub_create_relation`, choose user-facing `name` and `inverseName` for how the relation appears from both sides in the Builder/detail panel. `name` is shown when the current record is on the relation `to` side; `inverseName` is shown when the current record is on the `from` side. Leave either blank when the default related model name is clearer.
- Do not let a relation label point back to the current model. For `Postulante -> Documentos` as `one_to_many`, the `Postulante` detail should show `Documentos` or `Documentos del postulante`, not `Postulante`.
- If an existing relation label is ambiguous or names the same model being viewed, edit the relation `name`/`inverseName` in the Builder instead of creating duplicate fields or duplicate relations.
- For many-to-many concepts such as candidates with many skills or employees in many projects, use `many_to_many` unless the link needs attributes; if the link needs attributes, create a join model such as CandidateSkill with its own fields.
- Mark a field `unique: true` when a single value must not repeat inside the model, such as email, document number, SKU, or external id.
- Use model `uniqueKeys: [{ name, fieldNames }]` when uniqueness depends on a combination, such as candidate + vacancy, employee + period, sku + warehouse, email + organization, or documentType + documentNumber.
- If a uniqueness rule is important but one of the fields is optional or not known yet, state the assumption and ask before writing records that could create duplicates.

## Handoff To AI Agent Architect

When Base de datos (Data Hub) will be used by AI Agents, return a `dataContext` that includes:

- Base de datos (Data Hub) id/name.
- Model ids/names and any `uniqueKeys`.
- Field names, labels, types, required flags, `unique`, enums/options, date/time formats, sequence configuration and generated/read-only status, sensitive flags, and relation targets.
- Recommended least-privilege permissions per model, explicitly as a matrix for AI Agent DataHub tools: Leer (`read`), Crear (`create`), and Editar (`update`) for each model the agent may access; include `manage_schema` only for approved schema-admin agents.
- Fields that should be hidden from agents.
- Which model each agent tool should read or write.

When the user asks to add or configure the Base de datos tool on an AI Agent, the tool is not complete until model access is configured:

- Discover the agent tool with `bt_ai_agent_tools_discover`, get its schema with `bt_ai_agent_tool_get_config_schema`, prepare `initialConfig` with `bt_ai_agent_prepare_item_config`, and validate it with `bt_ai_agent_validate_item_config` before calling `bt_ai_agents_add_item`.
- For the technical `data_hub` action, `initialConfig` must include `dataHub`, `globalPermissions`, and non-empty `modelPermissions`.
- Every enabled model in `modelPermissions` must have an explicit permission decision for Leer (`read`), Crear (`create`), and Editar (`update`) according to the approved process. Do not report the tool as configured if the UI would show `0 habilitados` or no enabled model permissions.
- If the agent already has the Base de datos tool but `modelPermissions` is empty, missing enabled models, or missing per-model permissions, repair the existing action instance with `bt_action_instances_update_config` or prepare/validate a corrected config before saying the tool is ready.
- Verify with `bt_ai_agents_get`, `bt_ai_agents_list_items`, or `bt_action_instances_get_details` and summarize exactly how many models are enabled and which permissions they have.

For a write-only capture agent, prefer `read/create` on target models and avoid `update` unless the approved solution flow requires correction/editing.

## Handoff To Automation Engineer

When Base de datos (Data Hub) will be used by workflow automations, return a `dataContext` that includes:

- `dataHubId` and Base de datos (Data Hub) name.
- Model IDs/names for every workflow node that will search, create, update, or trigger.
- Field names, labels, types, required/optional flags, enum/options, date/time formats, sequence configuration and generated/read-only status, sensitive flags, and relation targets.
- Which Base de datos (DataHub) events should trigger workflows: `record.created`, `record.updated`, `record.deleted`, `record.linked`, or `record.unlinked`. The current UI no longer offers `record.status_changed` for new configurations.
- For `record.updated`, whether to filter by one property; if so, include its field ID, technical name, type, desired operator, and exact select/multiselect option values or other comparison target in `dataContext`. The Automation Engineer configures `updatedFieldCondition` for the workflow trigger.
- Which workflow nodes should be used: `on_data_hub_event`, `data_hub_search_records`, `data_hub_get_record`, `data_hub_create_record`, `data_hub_update_record`, `data_hub_archive_record`, `data_hub_delete_record`, `data_hub_link_records`, `data_hub_unlink_records`, or `data_hub_list_record_links`.
- Which fields should be written in `values` or `filters`, using technical field names from Base de datos (Data Hub).

For workflows, prefer `data_hub_search_records` or `data_hub_get_record` before updates or destructive actions when the exact `recordId` is not already known. Use `data_hub_archive_record` instead of `data_hub_delete_record` unless the user explicitly approves deletion. Normalize `date` and `datetime` values before writing so automation nodes can pass `values` directly.

## Handoff To Forms Architect

When a form will create Base de datos (Data Hub) records or write to Dynamic Tables, return a `formContext` that includes:

- Base de datos (Data Hub) id/name, model ids/names, or Dynamic Table ids/names.
- Target field names, labels, types, required flags, options, relation targets, date/time formats, and generated sequence fields that forms must not expose or map.
- Recommended form fields with stable keys and labels.
- Required static mappings such as source, initial status, channel, stage, or priority.
- Fields that should not be exposed in a public form.

Do not let the form duplicate model design. Use Forms for capture and mappings; keep durable structure, relations, uniqueness, and reporting fields in Base de datos (Data Hub) or Dynamic Tables.

## Expected MCP Tools

Use `bt_data_hub_*`, `bt_dynamic_tables_*`, and `bt_dynamic_records_*` tools. For solution discovery use `bt_apps_list` and `bt_apps_get`.
