# Issue tracker: Jira

Issues and specs for this repo live in Jira, project key `MHE`. Use the Atlassian MCP tools
(`mcp__claude_ai_Atlassian_MCP__*`), not a CLI. GitHub Issues on this repo is unused, so do not create issues
there.

Some operations below are primary tools, the rest are reached through the MCP's `discover`, then run with
`executeRead` / `executeWrite` (the tool `discover` names). Pass `cloudId` top-level, never inside `inputs`.

## Body format

Jira stores descriptions and comments as Atlassian Document Format. The MCP tools take no raw ADF, they convert from
`markdown` (the default) or `html`. Always write bodies as HTML with `contentFormat: "html"` on `createJiraIssue`,
`editJiraIssue` and `addOrEditJiraIssueComment`, never Markdown. Markdown loses task lists, panels, mentions and media,
and a Markdown read-modify-write strips them from an existing body.

* Element shapes: `executeRead` `getContentFormatGuide` with `inputs: {toolName: "<tool>"}`.
* Check boxes (like Acceptance Criteria):
  `<ul data-type="task-list"><li data-type="task-item"><input type="checkbox"> Criterion</li></ul>`
* Editing a body: read it with `responseContentFormat: "html"`, change only what's needed, write the full body back.

## Conventions

* Resolve the cloud id once per session with `getAccessibleAtlassianResources`, then pass it to every subsequent call.
* Create an issue: `createJiraIssue` with `projectKey: "MHE"`. Check `listJiraProjectIssueTypesMetadata` for the valid
  issue types before choosing one.
    * Two custom fields are required on create. "Products" (`customfield_10453`) is generally "Platform"
      (object `3133`). "Associated Company" (`customfield_10915`) is generally "Global" (object `3119`): if the work
      concerns a specific customer use that customer, and ask if it isn't clear. Both are CMDB object references, so
      copy the object payloads from a recent MHE ticket rather than guessing ids. To find one by name, search with
      `cf[10453] IN aqlFunction("Name = \"Platform\"")` (or `cf[10915]`) and read the field from a matching ticket.
    * Ask the user what the "Team" should be set to
* Make an issue a child of a parent: set the child's `parent` field to the parent's key, on create or via
  `editJiraIssue`. The parent is an `Epic`. Hierarchy is the parent field, never an issue link.
* Blocking: `createJiraIssueLink` with `linkType: "Blocks"`, `inwardIssue` the blocker, `outwardIssue` the blocked
  issue. Read an issue's links with `getJiraIssue` and `view: "evidence"` (`fields.issuelinks`).
* Other dependencies: `createJiraIssueLink` with `listJiraIssueLinkTypes` for the available types.

* When work starts on an issue:
    * If you can match the user of the agent to a user in Jira then assign the issue to that user
    * Transition the issue to "In Progress"
* Read an issue: `getJiraIssue` with the key (e.g. `MHE-4214`).
* Search: `searchJiraIssuesUsingJql`, e.g. `project = MHE AND status != Done ORDER BY updated DESC`.
* Comment: `addOrEditJiraIssueComment`.
* Apply / remove labels: `editJiraIssue` on the `labels` field. It replaces the whole set, so read the current labels
  first and write back the edited set.
* Change status: follow Workflow below. Other issue types: `listJiraIssueTransitions`, then
  `transitionJiraIssue` with the `transitionId`.
* Edit fields: `editJiraIssue`.

Branch names and commit messages carry the issue key as a prefix, e.g. `MHE-4214 Remove JBS Cactus and Tyson`. The
current branch is usually the fastest way to work out which ticket a session belongs to.

## Workflow

Story, Task, Bug and Spike share one workflow. Its transition names are verbs (`start work`), not status names, so
`transitionJiraIssue` by a status name such as "Done" fails. Pass the `transitionId`:

| From | Transition (id) | To |
|---|---|---|
| BACKLOG, where a new issue starts | plan (3) | Refining |
| Refining | refined (4) | Ready for Development |
| Ready for Development | prioritize work (2) | To Do |
| To Do | start work (8) | In Progress |
| To Do | Send to Backlog (15) | BACKLOG |
| In Progress | send to review (10) | Review |
| Review | send to deploy (12) | Rollout |
| In Progress, Review | send to done (14) | Done |
| any | Canceled (9) | Canceled |

Each hop is its own call. From BACKLOG:

* In Progress: 3, 4, 2, 8
* Rollout: 3, 4, 2, 8, 10, 12
* Done: 3, 4, 2, 8, 14

Done needs "Team" (`customfield_10001`) set. Sub-tasks, Epics and any status not in the table (Rollout onwards) have
their own transitions and ids: list them with `listJiraIssueTransitions`.

## When a skill says "publish to the issue tracker"

Create a Jira issue in project `MHE`.

## When a skill says "fetch the relevant ticket"

Take the issue key from the current branch name and call `getJiraIssue`. If the branch carries no key, ask which ticket
rather than searching blind.

## How the tracker closes work

The agent closes a ticket itself once its work is merged to the default branch: comment what landed (commit or PR), then
transition it to `Done`. Merging does not close a ticket on its own.

## Wayfinding operations

Used by `/wayfinder`. The **map** is an Epic with **child** issues as tickets.

* **Map**: an `Epic` labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog in its description.
* **Child ticket**: an issue whose `parent` is the map. Label `wayfinder:<type>` (`research`/`prototype`/`grilling`/
  `task`). Once claimed, the ticket is assigned to the driving dev.
* **Blocking**: `Blocks` issue links, as in **Blocking** above. A ticket is unblocked when every issue that blocks it is
  in a done-category status.
* **Frontier query**: `searchJiraIssuesUsingJql` with `parent = <map> AND statusCategory != Done AND assignee IS EMPTY
  ORDER BY rank`, then drop any with an open blocker (read via `getJiraIssue` `view: "evidence"`); first in map order
  wins.
* **Claim**: assign the ticket to the driving dev, the session's first write.
* **Resolve**: `addOrEditJiraIssueComment` with the answer, transition to `Done`, then append a context pointer (gist +
  link) to the map's Decisions-so-far.
