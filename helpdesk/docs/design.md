# helpdesk

## Purpose
Masters for the helpdesk suite: teams and agents, priorities, ticket types, tags and per-company settings.

## Dependencies
`party`, `company`, `number_sequence`.

## Models
`hd_team` (assignment: manual / round_robin / load_balanced), `hd_team_member` (user, capacity), `hd_priority` (level 1–4),
`hd_ticket_type`, `hd_tag`, `hd_settings` (one per company: default team and priority, auto-close days, CSAT on/off, acknowledgement, **restrict agents to their teams**, the site's public address for emailed links, a reply signature and the business name).

## Functions
`create_/set_/get_/search_` for each master, `add_team_member`, `remove_team_member` (deactivates), `list_team_members`,
`set_settings`, `get_settings` (id = company id), `my_teams` (the teams the caller belongs to), `public_ticket_types` (open to visitors: the kinds of request they can pick), `seed_helpdesk` (idempotent, on install and upgrade).

## Roles
Any signed-in member reads; `hd_admin` writes (checked here as `helpdesk.hd_admin`). Other plugins write through `via:*`.

| Role | Use |
|---|---|
| `hd_agent` | Works tickets and reads helpdesk masters |
| `hd_manager` | Agent rights plus team oversight and reporting |
| `hd_admin` | Creates and changes masters and settings |

`hd_agent` and `hd_manager` are enforced by `helpdesk_ticket` and the other helpdesk plugins, not by this one.

## Design
- Data is isolated per company (`company.company`); `hd_settings` has one row per company, keyed by the company id.
- `seed_helpdesk` runs on install and upgrade and is idempotent: it creates the starter priorities and ticket types.
- `public_ticket_types` is the only function open to visitors (read-only on `hd_ticket_type`), so a request form can offer the kinds of request.
- With `restrict_by_team` on, agents see only tickets of their own teams (applied by `helpdesk_ticket`).

## Events
None emitted here. **Schedule:** none.

## Boundaries
No tickets here; `helpdesk_ticket` owns them and links these masters.
