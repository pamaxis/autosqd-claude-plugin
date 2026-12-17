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
