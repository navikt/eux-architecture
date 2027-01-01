---
name: ten-jira-twg
description: >-
  Use Atlassian Teamwork Graph CLI (twg) to search, view, create, edit, comment
  on, link, and transition Jira issues in Nav's TEN project.
---

# TEN Jira via TWG

## Setup

- Use `twg`. If it is not on `PATH` on macOS or Linux, try `$HOME/.local/bin/twg`. If neither works, point the user to the [official installation guide](https://developer.atlassian.com/cloud/twg-cli/getting-started/installation/).
- For first-time OAuth sign-in, have the user run `twg login --site nav.atlassian.net` in their own terminal. Check access with `twg doctor --site nav.atlassian.net`. Do not request API tokens, open credential files, or bypass a permission error.
- For agent calls, use `twg --mode agent` and keep the explicit `-o json` in the examples. Check `twg help describe "<command path>"` before using an unfamiliar command or flag.

## Scope and safety

1. Always pass `--site nav.atlassian.net`. Every JQL query must be constrained by `project = TEN`. Put user-selected filters in parentheses after `AND` so an `OR` cannot widen the query. Use only `TEN-<number>` issue keys, including parents and both sides of a link.
2. Read the current issue before changing it, commenting, or linking. Before changing the summary, description, type, or status, compare the issue's `reporter.accountId` with the authenticated user's `accountId` from `twg user get --site nav.atlassian.net -o json`. If they differ or either ID is missing, warn the user and get confirmation before proceeding. A standalone comment does not require this reporter check.
3. Ask the user before deleting anything or removing an assignee. Do not automatically retry a write with an uncertain outcome. Read back the issue first.
4. Write concise issue text in Norwegian. Use Markdown for descriptions and comments, let TWG convert it to Jira's format, and use a temporary UTF-8 file for structured text. Remove it after use.

The TEN Kanban board is `214`. Its statuses include `Ikke klart til arbeid`, `Klar til arbeid`, `Under arbeid`, `Test`, `Produksjonssatt`, and `Lukket`. Discover the transitions available on the specific issue rather than assuming the order.

## Search and read

Use JQL, including for text searches and duplicate checks. Present key, summary, status and assignee as relevant. If the result is paginated, report the limit or use the returned cursor to continue.

```bash
twg jira workitem query --site nav.atlassian.net \
  --jql 'project = TEN AND (assignee = currentUser() AND status != "Lukket") ORDER BY updated DESC' \
  --fields summary,status,assignee --limit 20 -o json

twg jira workitem get TEN-123 --site nav.atlassian.net \
  --fields summary,issuetype,status,assignee,reporter,description -o json
```

Add `--comments` to `get` only if comments are needed. Use the native issue read, not a search snippet, to verify fields.

## Create

Confirm the summary and type if unclear. For a bug, the TEN issue type is `Feil`. Check for duplicates and discover required fields before creating. Use the field IDs and allowed values returned by Jira. Unless the user specifies otherwise, set `--assignee me`. For an explicit request to leave the issue unassigned, omit `--assignee` only if the project default leaves it unassigned, or use a supported create-time unassigned value. If neither can be confirmed, ask before creating; do not silently assign the issue to the user.

```bash
twg jira workitem field create-metadata --site nav.atlassian.net --space TEN --type Feil -o json

twg jira workitem create --site nav.atlassian.net --space TEN --type Feil \
  --summary '<issue summary>' --description-file '<description file>' \
  --description-format markdown --assignee me -o json
```

Read back the returned `TEN-<number>` and verify the type and assignee. Report the key and URL.

## Edit or assign

Apply the reporter check when required. Inspect editable fields before updating, then change only the fields the user requested. Use `--assignee me` or the target user's verified Atlassian account ID. Use `--assignee none` only after explicit confirmation.

```bash
twg jira workitem field update-metadata --site nav.atlassian.net \
  --id TEN-123 --include-system-fields -o json

twg jira workitem update --site nav.atlassian.net --id TEN-123 --summary '<new summary>' -o json
```

To update a description, use `--description-file` and `--description-format markdown` as for creation. Read back the changed fields.

## Transition

After the reporter check, list available transitions without `--transition-id`. Select the exact ID matching the requested status. If the transition requires a field or resolution the user has not specified, ask rather than inventing a value.

```bash
twg jira workitem transition --site nav.atlassian.net --id TEN-123 -o json
twg jira workitem transition --site nav.atlassian.net --id TEN-123 \
  --transition-id '<returned transition ID>' -o json
```

Read back the issue and confirm its status.

## Comment and link

Read the relevant issues first. When linking two issues, check for an existing link and confirm the link type and direction from Jira. Verify the comment or link after writing.

```bash
twg jira workitem comment create --site nav.atlassian.net --issue-id TEN-123 \
  --body-file '<comment file>' --body-format markdown -o json

twg jira workitem link-types query --site nav.atlassian.net -o json
twg jira workitem link query --site nav.atlassian.net --issue-id TEN-123 -o json
twg jira workitem link workitem --site nav.atlassian.net --id TEN-123 \
  --target-id TEN-456 --link-type-id '<returned link type ID>' -o json
```
