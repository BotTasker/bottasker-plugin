---
name: bottasker-dynamic-module-architect
description: Create, edit, publish, and operate BotTasker Dynamic Modules with custom properties, list columns, ficha layouts, widgets, records, relations and per-user access. Use for módulos dinámicos, not Base de datos models or Dynamic Tables.
---

# BotTasker Dynamic Module Architect

Respond in the user's language. A dynamic module is a custom sidebar entry with its own records, list columns, and ficha layout in one BotTasker solution. Use this skill for that capability, e.g. a module for inventory inspections, applications, invoices, or service requests. An existing native module, Base de datos model, or Dynamic Table has a different contract.

## Choose the operation

**Create a new module:** the open page only identifies the solution. Ignore its active module ID. Call `bt_dynamic_modules_list_managed` to check whether the exact requested draft already exists. Otherwise call `bt_dynamic_modules_allocate_ids` with `{"appId":"<solution ID>","count":N}` and no `moduleId`. Reserve the returned `newModuleId` (`ids[0]`) exclusively for the new module. Use the remaining UUIDs for its fields, options, rows and widgets. Validate with `{"appId":"<solution ID>","definition":{...}}`, then save with `{"appId":"<solution ID>","moduleId":"<newModuleId>","revision":0,"definition":{...}}`. Read back that same new ID. If Tasky has the requested draft already, verify before deciding whether a retry is needed.

**Edit an existing module:** first resolve its ID from the user's request or an exact name match. Read its draft and update the requested properties in the complete returned definition. Retain its ID and use the latest draft revision. The page context can identify a module when the user expressly refers to the one they have open.

## Find the solution and module

1. Use the current Tasky solution context if the user refers to it; otherwise resolve the solution with the established BotTasker solution tools. Use its exact `appId` in every operation.
2. Call `bt_dynamic_modules_list_managed` for design work and `bt_dynamic_modules_list_visible` for published records. Resolve an existing module by its exact ID; clarify only genuine ambiguity. Reuse a matching module when the user wants to continue its design.
3. Use `bt_dynamic_modules_get_draft` before editing and `bt_dynamic_modules_get` to inspect the live properties and publication revision.

## Design and publish

- Define the actual process, which information belongs in each property, which columns help scan, and which fields should stand out in the ficha. Use the minimum useful number of columns and widgets. Retain the current design and IDs except for requested changes.
- Allocate IDs in one call and keep them through retries. The sole reserved field ID is `title`, a visible required text field included in columns and searchFields. For example, a new module with two extra fields, two select options, two rows and two widgets needs nine IDs including the module ID.
- A definition has `name`, Material Symbols `icon` (e.g. `assignment`), `fields`, `columns`, `searchFields`, and `rows`. A field has `id`, `label`, and `type`. Use `options: [{"id":"<UUID>","label":"Pendiente"}]` for select/checklist; reference the option ID in records. Omit optional properties that do not apply, e.g. `currency` for a percentage. Use `targetModule` for a relation to another published module in the same solution, or omit it for a self-relation.
- Set `indexable:true` on searchable text properties. Keep `searchFields` to the title and a few text fields. `filterFieldId` accepts a visible select property. `columnPins` can fix a visible list column at either edge, and `columnWidgets` defines cell presentation by property ID and an optional second line.
- A ficha row has `id`, optional `label`, and `widgets`. Each widget has `id`, `type`, `fields` (source property IDs), and `span` (4, 6, 8, or 12 on a 12-unit grid). Good fits include `progress` or `gauge` for percentage numbers, `stages` for select, `deadline` for date, `related` for relation, and `paragraph` for longer text. Set `listActions.archiveSingle` or `archiveBatch` when requested.
- Validate using `bt_dynamic_modules_validate_definition`; pass moduleId on edits to check compatibility with the publication. Save the complete validated definition using `bt_dynamic_modules_save_draft` with `revision:0` for creation, or the current draft revision for edits. Read back the draft. Only publish the verified revision via `bt_dynamic_modules_publish`. Respect Tasky's approval action and verify the live definition after approval. Never report an action as completed when it is still pending.
- On an incompatible change, verify that the intended module ID and every published field were carried forward. If creating a new module, validate without moduleId and use the allocated newModuleId when saving. Repeating the same rejected call does not make progress. A revision conflict means you must reload and merge the requested change into the latest definition. Preserve publication compatibility, especially stable property and option IDs. Do not remove required historical data to force a publish. Archive/restore with `bt_dynamic_modules_set_archived` only after explicit approval.

## Operate fichas

- Search using `bt_dynamic_modules_list_records`. Use a `page` for sorted lists and totals, or the opaque next cursor for forward paging. Use `titlesOnly:true` to find relation targets by name. If several matches exist, use available context or clarify before mutation.
- Read the exact record using `bt_dynamic_modules_get_record`. Use the published `permissions.write` and `permissions.archive` flags to check edit and archive access before proposing changes. If the tool denies access, report it directly. Use `bt_dynamic_modules_save_record` with the current record revision and module `publishedRevision`. For creation set revision 0. Allocate record UUIDs and operation UUIDs with `bt_dynamic_modules_allocate_ids` scoped to the module. Keep the same recordId and operationId when retrying the same mutation. If Tasky reports an interruption after saving, read back the record by its ID, or search the indexed title when the ID is missing. Continue with the saved record and only create again after verifying the original write did not create it. Updates send only changed values.
- Set values by field ID: text or ISO date, number, boolean, select option ID, `{"kind":"relation","ids":["<record UUID>"]}`, `{"kind":"checklist","checked":["<option UUID>"]}`, or `{"kind":"series","points":[{"date":"2026-11-30","value":25}]}`. A file value requires an existing upload ID from that dynamic module's attachment flow. A Files module ID or arbitrary URL does not stand in for that upload ID.
- Verify with `bt_dynamic_modules_get_record` and use `bt_dynamic_modules_list_history` for audit. Archive or restore one record with `bt_dynamic_modules_set_record_archived`. Archive explicit selections via `bt_dynamic_modules_archive_records`. For all matches, call `bt_dynamic_modules_preview_archive_matching`, show its count and exclusions, and use `bt_dynamic_modules_archive_matching` with precisely the same criteria, epoch, publication and count. If any of those change, preview again and obtain fresh approval.

## Manage access

Use `bt_dynamic_modules_list_access` to identify the organization user and their direct grant. Take explicit approval before `bt_dynamic_modules_set_access`, using the exact user and module IDs. Read is required for write or archive. These permissions are additive with roles, and removing direct access does not revoke role access. Verify the grant after saving. Never grant access to resolve your own authorization errors.
