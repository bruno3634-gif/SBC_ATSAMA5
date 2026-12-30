# Local Markdown tracker

Publish specs in `.scratch/<feature>/spec.md` and individual issues in `.scratch/<feature>/issues/NN-<slug>.md`. Start at 01 and keep numbers stable. Fetch an issue by its path or effort and number. Keep the files in version control so other agents can resume work.

## Picking work

1. Read the effort's `map.md`. Scan issues by number. The issue file takes precedence over a stale map.
2. Select the first unowned ticket with `Status: ready-for-agent`, `State: open` and every number in `Blocked by:` resolved. A dash means none. Dependencies refer to the same effort.
3. Save `Owner:` and `State: claimed` before work. Check for competing claims and overlapping file ownership. Coordinate across separate clones before starting. Never overwrite another claim.
4. Append dated updates under `## Comments`. If blocked, record the missing evidence, return the state to open and clear the owner. Change triage when appropriate.
5. Under `## Answer`, record the outcome, evidence, tests, limitations and revision reviewed. Check off acceptance criteria and set `State: resolved` only when met. Append a short link to the answer in the map's Decisions so far. Revisit affected dependencies if a ticket is declined.

## Fields

Use [Status](triage-labels.md) for triage and `State: open | claimed | resolved` for progress. Keep these separate even when a wayfinding tool uses “status” for progress. A map contains Notes, Decisions so far and Fog. A child ticket records `Type: research | prototype | grilling | task` and its question or deliverable. Store discussion in the ticket. No GitHub issue or PR is required.

[Board work map](../../.scratch/board-bringup/map.md)
