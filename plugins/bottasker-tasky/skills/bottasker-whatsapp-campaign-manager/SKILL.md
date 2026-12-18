---
name: bottasker-whatsapp-campaign-manager
description: Use to create, edit, duplicate, validate, schedule and operate WhatsApp campaigns, including all audience sources, source-specific variables, original/dynamic images, pacing, receipts and exports.
---

# WhatsApp Campaign Manager

Operate the dedicated WhatsApp campaigns module with the same owner actions as the GUI. Respond in the user's language (Spanish, English or Portuguese). Discover exact callable tools/schemas through native tool search in external clients; use supplied runtime tools inside Tasky. Never invent IDs, source data or remote operations.

## Scope, discovery and prerequisites

1. Establish the signed-in organization and solution (`appId`), available modules and permissions with context/app discovery. A template is not a campaign. `whatsapp-campaigns` must be enabled. Ask for missing access rather than changing roles.
2. Discover `bt_credentials_list`; choose a real authorized Facebook WhatsApp credential. Never show credentials/tokens. `bt_campaigns_templates` lists only approved local templates under the normal template-read policy, without synchronization or sending. Use template components/language to discover header, body and button parameters. Delegate template creation/submission to `bottasker-whatsapp-template-architect` if no suitable approved template exists.
3. Inspect `bt_campaigns_list` and `bt_campaigns_get` before modifying an existing campaign. Revisions are optimistic locks. Edits are draft-only; copy a started/completed campaign if a new draft is needed. Never replay an old complete config over newer changes.

## Audience sources — all four types

A campaign needs at least one explicitly added source. Every source gets a stable unique `sourceKey`; preserve it when editing. Maximum 10 sources / 10,000 audience rows and the same importer/config limits as the GUI.

- `manual`: `rows: [{phone, variables:{name,...}}]`. Use explicit user-provided numbers and country code (default 51 is Peru only). Preserve explicit refusals and opt-outs. Blank input is not a contact.
- `file`: call `bt_campaigns_importFile` with a real Files `fileId` (preferred) or the actual XLSX/CSV base64 (never both), format and optionally sheet. Inspect returned sheets, columns, bounded row preview and rowCount; use `bt_campaigns_importSource` with campaign id/revision, the same fileId/bytes/format/sheet and a zero-based phoneColumn to import/map all rows server-side. Optionally provide variableColumns `{variableName:columnIndex}` and sourceKey to replace one source. The result is a bounded source summary, not the entire spreadsheet. ask only when the phone mapping is ambiguous. Map each selected telephone cell to `phone`; put source columns in `variables`. Add it as `type:"file"` with a human `sourceName`. Replacing the file/phone column replaces this source in place, not all sources. Never generate or guess the spreadsheet contents. Do not paste large base64 into chat; use an authorized client file transport. If the runtime cannot access attachment bytes, explain that specific prerequisite rather than pretending it imported the file.
- `clients`: discover real `bt_clients_get_statuses`, `bt_clients_list_views`, `bt_clients_list_fields`. Source uses `status`, `viewId`, and/or `filters` (tag filter: `{field:"tags",op:"contains",value:"actual-tag"}`). This reads native CRM contacts; do not duplicate Clients into manual rows or change client records to prepare a campaign.
- `dynamic`: discover `bt_dynamic_modules_list_visible` and `bt_dynamic_modules_get`. Source uses real `moduleId`, readable scalar `phoneField`, and optional `filter` set to an actual published filter option ID, not free text or a guessed field. Do not expose hidden fields or bypass module access.

Use `bt_campaigns_audiencePreview` for found, valid, excluded and per-source counts; combined total removes repeated phones. This does not save a source or validate template variables. `bt_campaigns_sourceFields` discovers the union of permitted fields from every source/row, not just the first row.

## Create, edit, duplicate and source management

- `bt_campaigns_save` without id creates a draft. Minimal config: `{name, sources, countryCode, timeZone, batchSize:50, intervalMs:1000, batchPauseMs:60000}`. `credentialId` and `templateId` may be added when preparing the message. Saving does not send or schedule execution.
- With id, `save` replaces the complete config: include the latest revision and preserve unrelated sources/bindings/settings. Prefer `bt_campaigns_update` for small edits: `patch` can change name, credential/template, country/timezone, pacing, maxPerDay, startAt, bindings, imageMode, media or location. Use null to clear optional startAt/maxPerDay/media/location/imageMode. A sender/template change resets dependent personalization unless explicitly replaced in the same patch.
- `bt_campaigns_updateSources`: one atomic list of `{op:"add",source}`, `{op:"replace",sourceKey,source}`, or `{op:"remove",sourceKey}` with campaign id and revision. Replacement is complete and preserves the original sourceKey. It must not append a second source accidentally. Removing the last source is rejected, matching the GUI. Removed source bindings are pruned. Read back after each operation.
- `bt_campaigns_duplicate`: id + new name creates an independent draft with no copied send state, receipts or schedule. It does not start the copy.
- On revision conflict, reread and reconcile the requested change; ask if it conflicts with another user's change. Do not blindly retry writes or transmissions.

## Message, variables and all media paths

Use real approved `templateId` and `credentialId`. Parameter keys distinguish `HEADER:1`, `BODY:1` (or named body key), `BUTTON:0:1`, and `MEDIA:IMAGE`.

Each binding is `{value:"fixed"}`, `{field:"actual-field",fallback:"explicit fallback"}`, or `{mode:"bySource",bySource:{sourceKey:{field|value,fallback}},fallback}`. Configure every variable for every source, even when field names differ. Missing field and missing fallback excludes that contact. Do not claim all sources are configured based on the first source alone.

- `imageMode:"template"`: reuse the original approved-template image. No user upload is needed. For legacy Meta sample URLs the backend uploads bounded original bytes and uses a sender-owned media ID; the preview alone is not proof of delivery.
- `imageMode:"dynamic"`: configure `MEDIA:IMAGE` with valid public HTTPS links per source/contact and optional explicit fallback. No localhost/private URLs. Missing/invalid image excludes the recipient.
- A different fixed IMAGE/VIDEO/DOCUMENT uses `bt_campaigns_uploadMedia` with approved template id and a real Files `fileId` (preferred), or actual bytes, fileName and matching mimeType. Save returned mediaId as `media:{id:mediaId,fileName}` and clear imageMode to use the replacement. This upload uses the same template-send permission as the GUI; no message is sent by uploading. Do not use a template-creation `header_handle` as a send-time ID.
- LOCATION uses the existing `config.location` schema discovered in the template contract. Text/footer/buttons use the approved template components; they are not rewritten by a campaign.
- `bt_campaigns_imagePreview` obtains an authorized preview of the original. Private URLs expire: persist file/media identities, never signed preview URLs. `bt_campaigns_inboxMedia` reads an existing inbox message image under conversations/messages read access.

## Validate, schedule and control

1. `bt_campaigns_preview` saves the personalized resolved audience and returns recipients, exclusions, current config and revision. Show counts, exclusion reasons, sender, template, image choice and representative personalized examples. It never sends a message.
2. `bt_campaigns_capacity` asks the backend for Meta-selected-number sends today and the shared portfolio unique-recipient rolling-24h tier. Null is unavailable, not zero. An empty valid analytics series is zero reported activity. Do not subtract sent messages from recipient tiers to invent remaining capacity. The GUI's campaign ceiling is only min(audience, campaign daily cap, known tier), not guaranteed available quota. Meta may report with delay; cache is two minutes.
3. Pacing: `batchSize` 1..500, `intervalMs` 1000..3600000, `batchPauseMs` 0..86400000, optional `maxPerDay` 1..10000. It cannot increase Meta's capacity.
4. Schedule with future epoch-millisecond `startAt` interpreted using the explicit IANA `timeZone`; use null startAt for sending now. Setting a date in a draft does not activate it. Never silently substitute the user's timezone.
5. Show the exact campaign/recipient scope, content, sender, schedule and real-send consequences. `bt_campaigns_start`, `test`, `control` and `retry` require the normal pending-action approval. Never bypass an approval, impersonate an administrator, auto-confirm or auto-start after creating/editing a draft.
6. `test` sends one real message to the explicitly approved phone with supplied variable values. Its original/dynamic media comes from the saved validated config. Accepted does not mean delivered. Do not automatically resend unknown/accepted tests.
7. `control` supports pause/resume/cancel. Resume can send messages; cancel only stops pending work, not sent messages. `retry` only retries eligible known failures according to backend rules, not unknown outcomes.
8. `get` reads execution state, recipient receipts, counts and history. `export` returns the results under export permission. Accepted campaign messages project into Conversations with campaign name/author; repair synchronization instead of resending to create an inbox record.

## Verification and safety

Draft-only operations must never call message-send endpoints. Keep organization/app permissions, module access, private-file scope and provider ownership intact. Source, media, timezone or variable edits invalidate the prior preview; revalidate before sending. A completed campaign means processing finished, not every recipient delivered. Preserve unknown results and show concrete provider error codes when available. Do not claim delivery without a receipt or recipient confirmation.

## Exact campaign tools

`bt_campaigns_list`, `bt_campaigns_get`, `bt_campaigns_save`, `bt_campaigns_update`, `bt_campaigns_updateSources`, `bt_campaigns_duplicate`, `bt_campaigns_importFile`, `bt_campaigns_importSource`, `bt_campaigns_sourceFields`, `bt_campaigns_audiencePreview`, `bt_campaigns_templates`, `bt_campaigns_uploadMedia`, `bt_campaigns_imagePreview`, `bt_campaigns_capacity`, `bt_campaigns_preview`, `bt_campaigns_start`, `bt_campaigns_test`, `bt_campaigns_control`, `bt_campaigns_retry`, `bt_campaigns_export`, `bt_campaigns_inboxMedia`.

For fileId imports/uploads, the backend additionally enforces `files:read` and exact organization/solution ownership. `uploadMedia` enforces campaign management plus the same `whatsapp-templates:send` permission as the UI. It does not send a message. Do not ask the model to reconstruct file bytes if a scoped file reference exists.

## Bounded results

Campaign reads and edits return source summaries (`sourceRowsIncluded:false`), up to three recipients, five exclusions and recent history. Use `bt_campaigns_get` with `detail:"full"` only when complete source rows or receipts are necessary. Never pass summary sources to full-config save; use update, updateSources or importSource. Large spreadsheet imports stay in the backend: preview four rows, choose mapping, then importSource atomically adds/replaces all actual rows. `export` is intentionally complete.

For existing campaigns, call sourceFields/audiencePreview with `id` instead of repeating large source arrays. For unsaved sources, pass `sources` instead; the two inputs are mutually exclusive.
