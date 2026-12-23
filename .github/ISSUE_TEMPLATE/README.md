# Issue Templates

The templates in this folder are **org-level defaults** for the entire
`amfeltlabs` organisation. They appear automatically in every `amfeltlabs/*`
repository's "New issue" picker unless that repo defines its own templates.

## Available templates

### Story (synced from `amfeltlabs/roadmap`)

A **repo-specific unit of work** — roughly a phase within one repo, with its
own acceptance criteria.

- **Required:** summary, acceptance criteria
- **Optional:** parent Phase, parent Feature, primary Capability, notes

### Task (synced from `amfeltlabs/roadmap`)

A **commit-sized work item** — roughly one task per commit.

- **Required:** summary
- **Optional:** parent Story, notes

### Bug

A report of a **defect, regression, or unexpected behavior**.

- **Required:** summary, reproduction steps, expected vs actual behavior
- **Optional:** environment, logs, impact, notes

## Issue hierarchy

```
Capability   (portal)
 └─ Epic     (amfeltlabs/roadmap)
     └─ Feature  (amfeltlabs/roadmap)
         └─ Phase    (amfeltlabs/roadmap; multi-repo only)
             └─ Story    (code repos)
                 └─ Task     (code repos)
```

Bug is orthogonal — defects exist outside the planning tree.

For the full design rationale see [ADR-038 — Issue tracking hierarchy](https://github.com/amfeltlabs/portal/blob/main/content/architecture/09-architecture-decisions/038-issue-tracking-hierarchy.md).

## Editing templates

| Template | Edit here? |
|---|---|
| `story.yml`, `task.yml` | ❌ — golden source lives in `amfeltlabs/roadmap/template-sources/`. An auto-PR will land changes here. |
| `bug.yml` | ✅ — owned by this repo, edit directly. |

## Type field

Each template sets `type:` so the Issue Type chip is applied automatically.
Issue Types are defined at the org level
(<https://github.com/organizations/amfeltlabs/settings/issue-types>) — if the
chip does not appear, the type may be missing from the org configuration.
