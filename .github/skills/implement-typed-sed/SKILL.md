---
name: implement-typed-sed
description: >-
  Implements a SED end-to-end with the Typed SED Pattern in eux-neessi
  (backend) and eux-web-app (frontend). It handles both brand-new SEDs and
  existing frontend SEDs that must be moved from the legacy API to the typed
  SED API. Covers the three creation flows: first SED in a new case, svarsed
  (reply to a received SED) and sakshandling (action on an existing case).
  Never commits or pushes.
---

# Implement Typed SED (eux-neessi + eux-web-app)

Implements a SED (e.g. `U008`, `H004`, `X008`) using the **Typed SED Pattern**. The frontend routes these SEDs through `usesTypedSedApi` in `eux-web-app/src/utils/sed.ts`. The backend gives each one its own `{Sed}Controller`, `{Sed}Service`, `{Sed}Dto` and `{Sed}Acl` in eux-neessi.

There are two modes:

- **`ny`** (new SED). The SED does not exist in eux-web-app yet. Build everything.
- **`migrering`** (refactor an existing SED). The SED already exists in eux-web-app on the legacy generic API. It is never in `usesTypedSedApi`, and usually has no dedicated `src/declarations/<sed>.d.ts`. Convert it to the typed API:
  - Implement the backend typed endpoints, which are often missing, or complete them if they exist.
  - Create or rewrite the TypeScript type from `{Sed}Dto`.
  - Adapt the frontend to that contract.

  **The UI must work exactly as before, using the same components wherever possible.** Only the data contract (DTO shape and paths) may change. See [`migration.md`](migration.md).

Detailed references (read before implementing):

- [`backend.md`](backend.md): eux-neessi files, code templates, tests.
- [`frontend.md`](frontend.md): eux-web-app files, registration lists, form wiring, tests.
- [`flows.md`](flows.md): the three creation flows end-to-end, plus reference SEDs.
- [`migration.md`](migration.md): converting a legacy SED to the typed API (mode `migrering`).
- [`lessons-learned.md`](lessons-learned.md): history and mistakes that have been fixed before. **Do not repeat them.**

## Safety rules — ALWAYS follow these

1. **Scope is only `navikt/eux-web-app` and `navikt/eux-neessi`.** Do not change eux-rina-api, eux-acl-generator or any other repo. Read them only.
2. **Never commit, push, open PRs or deploy.** Leave all changes uncommitted in the working tree for the user to review. Do not run `git commit`, `git push`, `gh pr create` or deploy workflows.
3. **Always start from the latest default branch and work on a feature branch.** The default branches are **`master` in eux-web-app** and **`main` in eux-neessi**. See Step 2.
4. **Never discard local work.** If a repo has uncommitted changes, stop and ask the user. Do not stash, reset or check out over it.
5. **Use the `eux-full-stack-dev` agent with model `claude-opus-5.5`** for the implementation (Step 4).
6. **Never invent field names or code values.** The ACL record must mirror the real NavSed fixture from eux-rina-api. `allowableValues` must match the eux-rina-api kodeverk. If you cannot find them, stop and ask.
7. **The backend DTO and the frontend TypeScript interface are one contract.** Field names must be identical and must change together in the same piece of work.

## Step 1 — Gather input

Required. Use `ask_user` for anything that is missing:

| Input | Example | Notes |
|---|---|---|
| SED type | `U008` | |
| Mode | `ny` / `migrering` | Detect it automatically and confirm with the user. In eux-web-app `origin/master`, search `src` for `isXnnnSed`, `XnnnSed` and the quoted code `'Xnnn'` / `"Xnnn"` (the grep is in [`migration.md`](migration.md) step M2). If it is already in `usesTypedSedApi`, stop, because the SED is already done. If it appears elsewhere (`allowedFeatures.ts`, `SEDEdit.tsx`, `sed.ts`, mocks, i18n), the mode is `migrering`; a SED being migrated is never in `usesTypedSedApi`, and `src/declarations/<sed>.d.ts` usually does not exist (create it). If there are no hits, the mode is `ny`. For `migrering`, also check whether eux-neessi already has `XnnnController` (see [`migration.md`](migration.md) step M1). |
| Flow(s) | `svarsed` | One or more of `forste-sed` (first SED in a new case), `svarsed` (reply to a received SED), `sakshandling` (action on an existing case). A SED can have several flows; U007 and U009 are both first SED and sakshandling. |
| Parent SED (svarsed only) | `U007` | The SED being replied to. |
| Strict or prefill-only reply (svarsed only) | strict | **Strict**: `svarPaaSedId` is required and the SED is created related to the parent. **Prefill-only**: the parent only pre-fills a draft, and the SED is created normally (H002, U002). See [`flows.md`](flows.md). Default: strict. |
| JIRA key (optional) | `TEN-1793` | Used in the branch name. |

Determine the BUC and the flows from eux-rina-api `src/main/resources/kodeverk.json` if the user is unsure.

## Step 2 — Prepare both repos (latest default branch + feature branch)

Run this for each repo. `<default>` is `master` for eux-web-app and `main` for eux-neessi. The branch is `feature/<JIRA>-<sed>` (e.g. `feature/TEN-1793-U008`), or `feature/<sed>` if there is no JIRA key. Use the same branch name in both repos.

```bash
cd ~/projects/<repo>               # locate the clone; ask if it is not found
git status --porcelain             # must be empty, otherwise STOP and ask the user
git fetch origin
git switch <default>
git pull --ff-only origin <default>
git switch -c feature/<JIRA>-<sed> # if the branch exists: ask whether to reuse it
```

If SSH to github.com is blocked, fetch over HTTPS with the gh credential helper:

```bash
git -c credential.helper='!gh auth git-credential' pull --ff-only https://github.com/navikt/<repo>.git <default>
```

Confirm with `git --no-pager log --oneline -1`. The output should match `gh api repos/navikt/<repo>/commits/<default> --jq .sha`.

## Step 3 — Discovery (before any code)

1. **The ACL shape.** Fetch the NAV fixture from `navikt/eux-rina-api` with `github-mcp-server-get_file_contents`:
   - path `src/test/resources/v44/<domain>/<SED>-NAV.json`, where domain is `horizontal`, `unemployment`, `administrative`, `family`, `pension`, `sickness`, …
   - browse `src/test/resources/v44/` if you are unsure of the name
   - use the `-NAV` file, not `-EU`
2. **Kodeverk.** Code lists are in `eux-rina-api` `src/main/resources/kodeverk/`. BUC definitions are in `src/main/resources/kodeverk.json`. You can also run the `sed-flyt-neessi-rina` skill for a field-by-field mapping overview.
3. **Parent SED (svarsed).** Check whether `integration/eux/rina/dto/{Parent}Acl.java` already exists in eux-neessi. If it does, reuse it.
4. **Pick reference SEDs.** Use the table in [`flows.md`](flows.md). Read the reference implementation in both repos before writing code, and copy its structure and naming.
5. **Field list.** List every form section and field, with type, whether it is required, any code list, and any dependencies (e.g. section shown only when a radio is `ja`). Present this short plan to the user before implementing, unless they asked you to proceed autonomously.
6. **Mode `migrering` only.** Follow [`migration.md`](migration.md) steps M1–M2:
   - Check whether the backend typed endpoints already exist and are complete.
   - Build the **legacy path → DTO path** table for every field.
   - Find shared sections that other legacy SEDs also use.
   - Find SED-specific legacy actions and reducers (e.g. journalføring).

   Include the table and the decisions about legacy-only fields in the plan.

## Step 4 — Implement with the `eux-full-stack-dev` agent

Delegate to **one** `task` call, so a single agent owns the whole DTO contract:

- `agent_type: "eux-full-stack-dev"`
- `model: "claude-opus-5.5"`
- `mode: "sync"`

The prompt must be self-contained. Include:

- Mode, SED type, flow(s), parent SED and strict or prefill-only, BUC.
- Absolute paths to both repos and the feature branch name. State that it must **not** switch branches, commit or push.
- The NavSed fixture JSON from Step 3, saved under `src/test/resources/json/<sed>NavSed.json` in eux-neessi, and the relevant kodeverk values.
- The chosen reference SEDs.
- For `migrering`: the legacy → DTO path table, the list of shared sections, the list of SED-specific legacy actions and reducers, and whether the backend already exists.
- The full contents of [`backend.md`](backend.md), [`frontend.md`](frontend.md), [`flows.md`](flows.md) and [`lessons-learned.md`](lessons-learned.md), plus [`migration.md`](migration.md) for `migrering`. Include them as text, because the sub-agent cannot see this skill.
- The order of work:
  1. **Backend first:** `{Sed}Acl`, then `{Sed}Dto`, `{Sed}Service`, `{Sed}Controller`, `{Sed}ServiceTest` and the `package-info.java` `@see` entry. For `migrering`, implement the backend fully if it is missing. If it exists, complete it: add missing endpoints, and add the fields the current UI needs.
  2. **Frontend second:** the TypeScript interface is copied from `{Sed}Dto` field for field. Then the registration lists, form sections, validation, mocks, i18n and tests. For `migrering`, also do M3–M4 in [`migration.md`](migration.md): reshape the existing type, components, validation and mocks to the DTO paths, switch SED-specific legacy actions to the typed URLs, and add the migration tests.
- The verification commands from Step 5, and an instruction to report changed files and test results.

## Step 5 — Verify

**Frontend (eux-web-app)**, which uses npm:

```bash
npm run typecheck && npm test && npm run build
```

There is no lint script; ESLint was removed. All three commands must pass. Then run the registration self-check from [`frontend.md`](frontend.md): grep the new SED and a sibling SED of the same flow, and compare the hit-sets.

**Mode `migrering`, additionally:**

- Grep the SED's components for leftover legacy paths. Every `_.get` / `updateReplySed` path for this SED must exist in `{Sed}Dto`.
- Confirm that SEDs still on the legacy API keep using the legacy URLs (the "other SED types keep using the legacy endpoints" test in `actions/svarsed.test.ts`).
- Confirm that shared sections still work for those legacy SEDs.
- **UI is unchanged.** Run `git diff master -- src/pages/SvarSed/SEDEdit.tsx src/applications src/components` and the section diffs. Confirm that no menu, section, field, label, option or validation message was removed or added. Confirm that existing components were reused rather than replaced. Any intentional deviation must be listed in the report.

**Backend (eux-neessi)**:

```bash
mvn -q test -Dtest=<Sed>ServiceTest
```

Local Maven often cannot resolve `no.nav.eux:parent-pom` from GitHub Packages, because it needs a token with `read:packages`. If it fails for that reason, report it and say that verification relies on CI. Still review the round-trip test by hand against the fixture.

**Contract check.** Diff the field names in `{Sed}Dto.java` (including nested records) against `src/declarations/<sed>.d.ts`. They must be identical, and the top level must match what the frontend sends (`sedType`, `sedVersjon`, `bruker`, …; `sak`, `sed` and `attachments` are stripped).

## Step 6 — Report back (no commits)

Report the following, and nothing more:

- Branch name and base commit in each repo.
- `git status --short` for each repo (all changes uncommitted).
- Verification results, and anything that could not be verified locally.
- Open questions: unclear code values, fields left out, and any contract changes that affect other SEDs (e.g. a shared section that was renamed).
- For `migrering`: the legacy → DTO path table, the legacy-only fields that were dropped or added to the DTO, and the shared sections or actions that were touched.
