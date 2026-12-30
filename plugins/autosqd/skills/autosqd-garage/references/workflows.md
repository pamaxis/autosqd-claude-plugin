# Auto[SQD] workflows

Read-only requests need no confirmation. Every write follows the confirmation sequence in SKILL.md.

| User wants to | Tools, in order |
|---|---|
| See ownership history | `list_my_vehicle_history` |
| Summarize a project's jobs and service history | `list_my_vehicle_history` → `get_private_project_context` |
| Start a new private project | confirm → `create_my_project` |
| Add a current or former vehicle to history | confirm → `add_vehicle_history_entry` (`createProject=false` unless asked) → `list_my_vehicle_history` to verify |
| Turn a history entry into a project | confirm → `convert_vehicle_to_project` |
| Log a service, repair, inspection or invoice | resolve project → confirm date, description, mileage → `record_service_history` → `get_private_project_context` to verify |
| Update the odometer | confirm → `update_vehicle_odometer` |
| Plan work | confirm → `create_project_job`; then `create_job_part`, `create_job_tool`, `create_job_reference` as needed |
| Move a job along | confirm → `update_job_status` or `update_project_job` |
| Log time spent | confirm → `create_job_time_log` |
| Record a purchase already made | confirm → `create_job_purchase`, optionally `allocate_job_purchase` |
| Attach a receipt or evidence | user-provided file or existing project document → confirm → `upload_job_evidence` or `link_job_evidence` |
| Add photos to a job | look at each photo and write its description (SKILL.md, "Photos need a description") → confirm → `create_job_photo_upload_slots` with a `description` per file → upload → `commit_job_photo_uploads` (or `upload_job_photo` with `description` for one file) |
| Add photos to an event | describe each photo → confirm → `create_event_photo_upload_slots` with a `description` per file → upload → `commit_event_photo_uploads` |
| Describe gallery photos that have no description | `photo_descriptions_v1` prompt: `list_photos_missing_description` → confirm the scope once → `start_photo_description_run` → `set_photo_descriptions` per batch, summary after each → `end_photo_description_run` |
| Set up recurring maintenance | `get_maintenance_context` → confirm → `create_maintenance_schedule` |
| Write or restore a how-to guide for a job | `get_job_guide_context` → confirm → `save_job_guide` / `restore_job_guide` |
| Record technical data (torque specs, fluids, capacities) | `get_technical_data_context` → confirm → `save_technical_data` |
| Track events (shows, track days, trips) | confirm → `create_project_event`, `link_job_to_event`, `link_photos_to_event` |
| Check a job against reality (cost, time, parts) | `get_job_reality_check`, `get_job_procurement` |
| Share a project | `get_shareable_link` (only shares what is already public or shareable) |

## Example prompts

- "Show my vehicle ownership history."
- "Summarize the jobs and maintenance for my Boxster project."
- "Record that I changed the oil on 2026-11-01 at 100000 km. Ask me to confirm first."
- "Add a sold 1998 BMW 328i to my history, without creating a project."
- "Add these three photos to the sill repair job, with a short description of each."
- "Describe my gallery photos that have no description yet."
