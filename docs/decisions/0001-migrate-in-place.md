# ADR-0001: Migrate one codebase in place, not seven parallel projects

**Context:** The goal is understanding *conversion* from ECU to SDV software.

**Options:** (a) Separate project per technology. (b) One function, migrated
in place, git tags per stage.

**Decision:** (b).

**Consequence:** `git diff v0 v3` shows exactly what changed — the artifact
is the diff, not the endpoint. Matches how OEMs actually migrate (brownfield).
Costs some clarity: later stages carry earlier baggage.
