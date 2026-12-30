---
name: autosqd-garage
description: Works with the user's Auto[SQD] garage through the Auto[SQD] connector (also written AutoSQD). Use when the user asks about their vehicles, ownership history, cars they own or sold, a vehicle or restoration project, jobs, maintenance schedules, service history, oil changes, repairs, parts, tools, receipts, odometer readings, or wants to record, log, plan or update any of these in Auto[SQD].
---

# Auto[SQD] garage

The Auto[SQD] connector reads and updates the connected user's own garage: vehicle ownership history, vehicle projects, jobs, service history, maintenance schedules, guides, parts, tools, purchases, photos and events. Everything is scoped to the signed-in account.

## Finding the right project

1. Start from `list_my_vehicle_history` when the user names a vehicle or project rather than giving an ID. Filter by `make`, `model`, `year` or `ownershipStatus` when the user narrows it down.
2. Take the linked project ID from the matching history entry. If several entries match, list them briefly and ask which one is meant. Never guess between two vehicles.
3. Read `get_private_project_context` for that project before summarizing it or before any write to it, so the summary and the write are based on current data.

Use `search_public_projects` and `compare_project_to_community` only when the user asks about other people's public projects or a comparison. Never try to read another user's private projects, documents or invoices; decline such requests plainly.

## Writes always need explicit confirmation

Every tool that changes data takes a `confirmed` argument. Follow this sequence for every write without exception:

1. Gather the exact values (dates as YYYY-MM-DD, mileage with its unit, names, descriptions). Ask for anything required that is missing. Do not invent dates, mileages or prices.
2. Show a short summary of exactly what will be created or changed, on which vehicle or project.
3. Ask the user to confirm, and wait for a clear yes in a new message.
4. Only then call the tool with `confirmed=true`. Never set `confirmed=true` on the user's behalf or in the same turn as the summary.
5. Report the result with the returned ID, then read it back (for example with `get_private_project_context` or `list_my_vehicle_history`) when the user would want to see it verified.

If the user changes any detail after the summary, show the updated summary and confirm again.

## Photos need a description

Every photo upload needs a description: `upload_job_photo` takes `description`, and every file in `create_job_photo_upload_slots` or `create_event_photo_upload_slots` takes its own `description`. Uploads without one are refused.

1. Look at each photo before uploading it, then write 1-2 plain sentences (10-300 characters) saying what it shows: the area of the car, the parts and their condition, and the stage (before, in progress, after). Example: "Front left caliper removed, new braided hose fitted to the hard line."
2. Never mention number plates or registration numbers, VINs, addresses, place or business names, people's names, or text from documents or screens. If a person is visible, say "a person" at most.
3. Optional `tags`: up to 6 from engine, engine bay, interior, exterior, underside, bodywork, rust, paint, welding, wheels, brakes, suspension, exhaust, electrical, wiring, fuel system, cooling, gearbox, trim, glass, part, tool, workshop, before, in progress, after, damage.
4. A receipt, invoice or other paperwork is not a gallery photo: attach it with `upload_job_evidence` instead.
5. Include the descriptions in the confirmation summary, so the user can correct them before the upload. Descriptions show on the project's public photos when the project and photo are public.

To describe photos that are already in the gallery without a description, use the `photo_descriptions_v1` workflow prompt (`list_photos_missing_description`, then `start_photo_description_run` once the user confirms the scope, `set_photo_descriptions` per batch with a short summary after each, and `end_photo_description_run` when done or when the user says stop). It never changes descriptions the user wrote.

## Visibility and privacy

- New projects are private. Keep them private unless the user explicitly asks for public.
- `add_vehicle_history_entry` only creates a linked project when the user asks for one (`createProject=true`). If the user asks for a public project, say in the confirmation, in capitals, that the project will be PUBLIC and may notify followers.
- Edits to an existing public project change public content. Mention this in the confirmation when the project is public.
- Never change a project's visibility as a side effect of another request.

## Out of scope

- No bulk deletion of history or projects. The connector supports archiving single jobs (`archive_project_job`) and voiding single purchases (`void_job_purchase`) after confirmation, nothing wider.
- No purchases, orders or payments. `create_job_purchase` records a purchase the user already made; it does not buy anything.
- No access to the user's email.

See `references/workflows.md` for common request patterns and which tools they use.
