# NPD SOP Manual · Brainstorm Board

A live, no-login review board for the NPD team to check the NPDNE SOP Manual v0.1 against how the team actually works.

Rows are manual sections (Front matter, §1–§12, Appendices); columns are review stages: Missing from v0.1 → In v0.1, needs review → Done differently → Agreed. Editors pick their name from a team roster (managed under **Team**) so names stay consistent.

- **Front end:** this single `index.html`, served by GitHub Pages
- **Back end:** Supabase (`sop_board` schema). No direct table access; every read/write goes through passcode-checked `sop_*` functions
- **Access:** team passcode (edit) and view-only passcode, stored only as hashes in the database. They are **not** in this repo.
- **Audit:** every change is logged with the person's typed name; deletes go to Trash and can be restored
- **Checkpoints:** dated snapshots for director check-ins, with PowerPoint + CSV export

Process content only: no patient identifiers.

## Changing a passcode

Run in the Supabase SQL editor:

```sql
update sop_board.settings
set edit_hash = extensions.crypt('NEW-TEAM-CODE', extensions.gen_salt('bf', 10))
where id = 1;
-- view-only: set view_hash the same way
```

## Changing votes per person

```sql
update sop_board.settings set votes_per_person = 10 where id = 1;
```
