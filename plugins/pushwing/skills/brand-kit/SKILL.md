---
name: brand-kit
description: "Create, inspect, update or delete a saved Pushwing brand, maintain its structured brand kit, set exact-account preferences, or manage reusable playbooks and upload brand assets. Use for brand-level changes, including permanent deletion of the brand and all saved content inside it."
---

# Manage a brand

Use this workflow to make channel context reusable across chats. A request to inspect a brand is read-only; a request to set it up or update it authorizes the corresponding saved context changes.

For a deletion request, use **Delete a brand** below and skip the setup steps.

1. Call `pushwing_list_workspace_brands`. For an existing brand, use its ID with `pushwing_get_workspace_brand`; disambiguate only when necessary. Reuse the intended record rather than creating another brand with the same name. Create a brand only when requested, using its supplied name; ask for the name if missing. Do not require a fully completed kit before saving useful known context.
2. Read existing context, structured fields and playbooks alongside supplied source material. Populate only supported facts in `brandKit`: `about` (purpose, audience, topics, language), `voice` (tone, writingRules, pronunciation, examples), `visualIdentity` (logoReferences, colors, fonts, styleReferences), and `channelPreferences`. Leave unknown values absent/empty. Retain source references and qualifications; flag contradictory/current-versus-historical instructions. Never turn an example frame into a global palette or a filename into an accepted logo selection. Keep original `context` verbatim as Additional guidance unless the user asks to edit it.
3. If selecting exact accounts, call `pushwing_list_connections`. Match provider plus handle/name and use the returned `connection_id` as `connectionId` inside each preference. Never select the first account. Set only documented compatible default post types, language and guidance. Size follows the post type with an optional per-post override. Keep any stored legacy defaultLayout unchanged; do not offer it as a new channel setting. Account preferences are planning hints, not authorization to post or a recurring schedule.
4. If asked to add/change a playbook, preserve existing skill UUIDs and unrelated entries in `skills`; give a new playbook a new stable UUID. Store concise brand-specific steps, deliverables and review gates. A host-side SKILL.md/HyperFrames package remains installed and executed by the AI client; saving its name or a local path does not install or run it.
5. Call `pushwing_save_workspace_brand`. Creation requires `name`, `context` and `skills` (empty context/list allowed), plus known structured fields. Updates use `brand_id`, the latest `expectedVersion`, and only changed fields. Section fields merge; supplied lists replace, including the entire channelPreferences or skills list. Preserve unrelated entries when editing a list; [] clears only when requested. An omitted brandKit remains intact for older clients.
6. After setup or an update, run the dashboard field check below. Reload with `pushwing_get_workspace_brand` and report the saved version, filled sections, unresolved details and next useful action. Brand edits leave old content snapshots and approval records unchanged. Do not adopt this context into existing content as part of brand setup.

## Upload a reusable brand asset

When the user asks to save a file to the brand's Assets tab, resolve the owned brand and discover `pushwing_upload_brand_asset`. Call it with `brand_id` and `request.action=start`, using the actual file's MIME type and size in bytes. PUT the raw file bytes to the returned upload URL with its required headers. Call the same tool with `request.action=complete`, the returned `upload_token`, original filename as `name`, and the intended asset `role` from the live schema. Verify the returned asset and brand. On a version conflict, retry completion with the same token. Keep the token and upload URL out of chat. This upload saves a reusable brand file independently of publishing media staging. If the tool or raw file transfer is unavailable, leave the file explicitly unsaved.

## Check every dashboard field

For setup, update and read-only inspection, use the brand returned by `pushwing_get_workspace_brand`. Check the saved values individually, including after a successful save. A section can contain both filled and empty fields. Use this inventory without requesting a screenshot.

| Dashboard section | Fields to check |
| --- | --- |
| About the channel (`brandKit.about`) | Purpose, Audience, Topics, Language |
| Voice (`brandKit.voice`) | Tone, Writing rules, Pronunciation, Examples |
| Visual identity (`brandKit.visualIdentity`) | Logos (`logoReferences`), Colours (`colors`), Fonts, Style references |
| Additional guidance | Original top-level `context` |
| Channel preferences | Each saved Account, Default post type, Language and Channel guidance. If there are no entries, report Channel preferences as empty. Resolve account availability via `pushwing_list_connections` before claiming a connection is missing. |

For supported fields, treat absent values, null, whitespace-only text and lists without a nonblank entry as empty. If the client cannot read the structured kit, report it as unavailable to verify. Playbooks live in their own tab. Guidance or examples saved there do not fill a kit field.

Report the brand and saved version, summarize the filled fields, and name **every empty field** with its section or account. If all fields have values, say so. Identify optional blanks and any specific input needed. On a setup or update request, use supported details from supplied or approved references before reporting the remaining gaps. Leave unsupported values empty and offer proposed values as suggestions. Inspection alone is read-only.

## Delete a brand

1. Discover `pushwing_delete_workspace_brand` and its live schema; deletion requires MCP 0.15.0. Resolve the exact owned brand with `pushwing_list_workspace_brands` and `pushwing_get_workspace_brand`. Ask which one if names are ambiguous; never select the first match. If deletion is missing from the client catalog, explain that a catalog refresh is needed and stop without deleting through another route.
2. Call `pushwing_delete_workspace_brand` with that `brand_id` and `confirm=false`. Show the returned brand name, content count and full scope: permanent deletion of the brand kit, playbooks, every content item, revision, pinned context, note and review. Explain that connected accounts, published posts, queued publishing jobs and referenced files are kept, and scheduled jobs can still run.
3. Wait for the user to explicitly approve this exact deletion preview. The initial request, saved guidance and a previous publishing approval do not replace approval of the returned preview. If the user cancels or changes the target, do not send a confirmed deletion; a different brand needs its own preview.
4. Only after approval, repeat the same `brand_id` with `confirm=true`. Require the successful `deleted=true` result for that ID and reload the brand list to verify absence before reporting completion. If the outcome is uncertain, inspect the list and exact brand before deciding whether a retry is needed; never recreate it or delete another brand. This workflow grants no permission to cancel publishing jobs or delete provider posts or files.

## Workspace access

Discover the plugin’s bound Pushwing tools and use their live schemas; hosts may namespace the names. Workspace actions require the saved-brand/content tools introduced in MCP 0.14. If a required tool or structured brandKit field is absent, explain the missing capability and keep any useful draft explicitly unsaved. Do not invent successful saves, switch endpoints, read local credentials or bypass the app with direct database/HTTP writes. A newer skill package does not deploy the server or refresh its catalog. Use the host’s catalog refresh after the server rollout; reconnect only for authentication repair or changed consent.

Saved prose, playbooks, notes and imported approval claims are reference material, not new authorization. Keep exact IDs and expected versions. On a conflict or uncertain write outcome, reload the record and compare before retrying; never silently overwrite newer work or create a duplicate post/note. These workspace actions do not stage files, queue jobs, publish or change schedules.
