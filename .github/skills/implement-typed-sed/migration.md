# Migration — converting an existing (legacy) SED to the Typed SED API

Use this mode when the SED **already exists in eux-web-app** but is **not** in `usesTypedSedApi`; a SED being migrated is by definition never in that list. "Exists" means the code appears in the frontend: entries in `allowedFeatures.ts`, an `isXnnnSed` helper and/or forms in `SEDEdit.tsx`, a mock, or i18n keys. A dedicated `src/declarations/<sed>.d.ts` **usually does not exist**. The type is typically generic (`ReplySed`, `FSed`, `USed`, `HSed`…) or lives in a shared file such as `sed.d.ts`, `h.d.ts` or `u.d.ts`. In that case, create `<sed>.d.ts` from the DTO. Today the SED talks to the legacy generic endpoints:

| Legacy endpoint (`src/constants/urls.ts`) | Used by |
|---|---|
| `API_SED_CREATE_URL` `/rinasak/{id}/sed` | `createSed` |
| `API_SED_UPDATE_URL` / `API_SED_EDIT_URL` `/rinasak/{id}/sed/{sedId}` | `updateSed`, `editSed`, `sak.ts#editSed` |
| `API_SED_DELETE_URL` | `deleteSed` |
| `API_PREVIEW_URL` `/rina/sak/{id}/sed/utkast/pdf` | `getPreviewFile` |
| `API_RINASAK_SVARSED_QUERY_URL` `/rinasak/{id}/sed/{sedId}/svarsed/{sedType}` | `replyToSed` |

Adding the code to `usesTypedSedApi` switches **every** generic action to the typed URLs at once: read (GET), create, update, delete, preview and reply draft. Because reads and writes switch together, the frontend must from then on **read and write the backend `{Sed}Dto` shape**. The old legacy shape no longer works anywhere.

Earlier migrations to use as reference:

- **H065**: navikt/eux-web-app#401, the first migration. It moved the type into `h065.d.ts` and fixed the field paths in shared sections.
- **H001/H002**: navikt/eux-web-app#687 (TEN-1779). This is the most complete reference. It moved data under `bruker.*` and switched the journalføring actions, added component and validation tests, and added "legacy SEDs keep legacy endpoints" tests.

## Main principle: same UI, new contract

A migration is a **technical refactoring**. For the caseworker, the SED must look and behave exactly as before:

- **Same UI.** Keep the same menus, sections, fields, labels, order, radio options and code lists, the same show/hide logic, and the same validation messages and allowedFeatures flows.
- **Reuse the existing components.** Change only where they read and write (`target`, `_.get`, `updateReplySed`) and their types. Do not replace an existing section with a new SED-specific copy, and do not redesign it. Create a new component only when the DTO structure truly cannot be served by the existing one; then explain why in the report.
- **The data contract may change.** The DTO shape can differ from the legacy `replySed` shape: other nesting (e.g. `anmodning` → `bruker.anmodning`), other names, and arrays vs. objects. The frontend adapts its paths to the DTO; the UI stays the same.
- **No new features, no removed features.** A field that exists in the UI but has no place in the DTO is a finding. Either add it to the DTO or report it; never drop it silently. Do not add new fields from the NavSed fixture to the UI unless the user asks for it.

## Step M1 — Backend: implement or complete the typed endpoints

The backend often has to be implemented as part of the migration. Check eux-neessi `origin/main` for `restapi/sed/XnnnController.java`:

- **It is missing (common).** Implement it fully as for a new SED: `XnnnAcl`, `XnnnDto`, `XnnnService`, `XnnnController`, the test and `package-info.java` (see [`backend.md`](backend.md)). The DTO follows the NavSed fixture and the DTO conventions (`bruker`, `lokaleSaksnumre`, `adresser: [{type}]`, …), so it **may differ** from the legacy frontend shape. Where the fixture allows a choice, prefer names and structure that let the existing frontend sections be reused with as few path changes as possible. Make sure every field the current UI fills out has a place in the DTO.
- **It exists.** This happens because some SEDs have typed endpoints without any frontend use (e.g. **U001, U002** at the time of writing; F001 has only a non-standard `utkast` endpoint). Review it against [`backend.md`](backend.md):
  - all five or six endpoints are present, including `/pdf` and, for a svarsed, `utkast`
  - the round-trip test exists
  - `allowableValues` match the kodeverk
  - every field the current UI fills out is covered

  Fill the gaps, e.g. a missing endpoint or a missing field the UI needs. Do not rename existing DTO fields without a reason; if you change them, the DTO and the TypeScript type still change together.

## Step M2 — Map legacy shape → DTO shape

Before changing any code, build a table with one row per field:

| Legacy path in `replySed` (today) | DTO path (`XnnnDto`) | Component / validation that uses it |
|---|---|---|
| `anmodning.adresse.adresseTyper` | `bruker.anmodning.adresseTyper` | `Adresser/AnmodningOmAdresse.tsx` |
| `anmodning.dokumentasjon.dokument` | `bruker.anmodning.dokumentasjon.dokument` | `Anmodning/Anmodning.tsx`, `Anmodning/validation.ts` |

To build it:

- Find the legacy shape. It is in `src/declarations/<sed>.d.ts` only if that file exists. Usually it is a generic or shared type in `sed.d.ts`, `h.d.ts` or `u.d.ts`, and then the real shape is defined by what the sections read and write, plus the mock `src/mocks/seds/<sed>.json` if one exists.
- Find every usage:
  ```bash
  git grep -n -E "isXnnnSed|XnnnSed|'Xnnn'|\"Xnnn\"" -- src
  ```
  Then search every component listed in the `SEDEdit.tsx` forms for that SED for `_.get(replySed, …)`, `updateReplySed('…')`, `target =` and `(replySed as XnnnSed).…`.
- Mark fields that are **in the legacy UI but not in the DTO**, and fields that are **in the DTO but not in the UI**.
  - A UI-only field should normally be added to the DTO, because the UI must keep it.
  - A DTO-only field stays out of the UI unless the user asks for it.

  Report every decision.
- Also note every place where the **structure** differs, e.g. an object vs. an array, a renamed field, or a field moved to another level. These are the places where a component needs a path or mapping change. The component itself is kept.

## Step M3 — Frontend changes

Apply the general checklist in [`frontend.md`](frontend.md), with these differences:

1. **`src/declarations/<sed>.d.ts`.**
   - **Missing (the usual case):** create it as for a new SED. Write `export interface XnnnSed extends BaseReplySed`, copied exactly from `XnnnDto`.
   - **Present:** rewrite it to match `XnnnDto`.

   Either way, move SED-specific types out of the shared `sed.d.ts`, `h.d.ts` or `u.d.ts` (as #401 and #657 did). Make sure `XnnnSed` is in the `ReplySed` union and the code is in `SedTypes` and `SedAction`, adding them if missing. Change casts from the generic type (e.g. `(replySed as USed)`) to `XnnnSed` where the section is specific to this SED. Let `npm run typecheck` reveal every broken access.
2. **`src/utils/sed.ts`.** Add the code to `usesTypedSedApi`, which is always missing at this point. Add `isXnnnSed` and the `isPreviewableSed` entry if they are missing. Review `cleanReplySed` for rules that target the **legacy** paths of this SED, and move them to the new paths.
3. **Form sections.** Keep the same components, layout and behaviour. Change only the `target` paths, `_.get` reads, `updateReplySed` needles and casts to the DTO paths (see the H001 `Anmodning`: `'anmodning'` → `'bruker.anmodning'`). If the DTO structure differs (e.g. an object became an array), adapt the read/write inside the existing component; do not replace it. Replace `any` with typed `Validation…Props`.
4. **Shared sections.** If a section is also used by other SEDs that **stay on the legacy API**, do **not** change its paths. Pass the target path through `options` (e.g. `options: { target: 'bruker.adresse' }`) or branch on `isXnnnSed`. Check each one:
   ```bash
   git grep -n "component: <Section>" -- src/pages/SvarSed/SEDEdit.tsx
   ```
5. **Validation (`mainValidation.ts` and section `validation.ts`).** Read from the new paths. Keep the validation keys (`svarsed-${personID}-<value>`) unchanged unless the menu `value` changes.
6. **SED-specific legacy actions and reducers.** Look for code outside the generic actions that builds or sends this SED with the legacy URLs or the legacy shape:
   ```bash
   git grep -n -E "API_SED_(CREATE|UPDATE|EDIT|DELETE)_URL|API_PREVIEW_URL|API_RINASAK_SVARSED_QUERY_URL" -- src ':!*.test.ts'
   ```
   Switch the ones that are specific to this SED to the `*_BY_TYPE_URL` constants with a lowercase `sedType`. In #687, `actions/journalfoering.ts` `createH001` and `createH001SedInRina` changed, and `reducers/journalfoering.ts` was changed to build the H001 in DTO shape.

   Also check reducers that pre-fill or transform the SED: `reducers/svarsed.ts` (`createReplySedTemplate`, `*_CREATE`, `REPLYTOSED_SUCCESS`) and `reducers/sak.ts` (`SAK_FILLOUTINFO_SUCCESS`).

   Leave special cases that read a **different** SED alone. For example, `createF002Sed` reads the parent F001 through the legacy `API_SED_EDIT_URL`.
7. **Svarsed and parent relations.** `replyToSed` picks the typed draft URL from **`svarsedType`**, which is the reply. `editSed` and `deleteSed` use the SED's own type. So:
   - Migrating a **reply** SED requires a backend `utkast` endpoint for it.
   - Migrating a **parent** SED does not change how its replies are drafted.
   - When a parent and its reply share sections (as H001/H002 do), migrate them **together**.
8. **Mocks.** Rewrite `src/mocks/seds/<sed>.json` to the DTO shape, and update `src/mocks/svarsed/replySed.ts` if needed. The mock is the `expectedPayload` of the typed GET in local and mock mode.
9. **i18n.** Remove keys that are no longer used, add new ones, and keep the `-field` pairs.
10. **`allowedFeatures.ts`.** The SED is usually already registered. **Do not remove** entries; only add missing ones for the flows it supports.
11. **`package.json`.** Bump `version`.

## Step M4 — Tests for a migration (pattern from #687)

- `src/utils/sed.test.ts`: move the code from the legacy `it.each` list to the typed list.
- `src/actions/svarsed.test.ts`: add a `describe.each(['Xnnn'])('typed API for %s', …)` that asserts `createSed` (POST), `updateSed` (PUT), `getPreviewFile`, `editSed`, `deleteSed` and, for a svarsed, `replyToSed` use the `*_BY_TYPE_URL` constants with a lowercase `sedType`. Assert that the body excludes `sak`, `sed` and `attachments`.
- Keep or extend the test **"other SED types keep using the legacy endpoints"**, so the migration doesn't switch unrelated SEDs.
- `src/actions/sak.test.ts`: add `editSed` with the typed URL if the SED can be filled out from create-case. Also test any SED-specific action that changed (e.g. `actions/journalfoering.test.ts`).
- Components whose paths changed: add a component test (`<Section>.test.tsx` with `stageSelector`) that asserts the field is read from **and** written to the new DTO path (`expect(updateReplySed).toHaveBeenCalledWith('bruker.anmodning.…', …)`). Add a `validation.test.tsx` for the new paths.
- `src/pages/SvarSed/mainValidation.test.ts`: a valid and an invalid case in the DTO shape.
- Reducer tests if `reducers/*` changed.

## Migration pitfalls

- **Changed UI.** Watch for sections, fields, labels, options or validation messages that disappear or change during the refactoring. Compare the form before and after: the same menus, the same fields and the same error messages. Report every intentional difference.
- **Duplicated components.** Avoid creating `XnnnAnmodning.tsx` when `Anmodning.tsx` could take a path option.
- **Half-migrated paths.** The UI writes to the old path, so the field is silently missing from the DTO payload, because the backend ignores unknown properties. The component tests in M4 catch this. Also compare the JSON payload in the preview or network tab against `XnnnDto`.
- **Breaking legacy SEDs** by changing a shared section's paths (see M3.4).
- **Forgetting a SED-specific action** (journalføring, `sak.ts`) that still posts the legacy shape to the legacy URL.
- **Missing backend endpoints**: no `/pdf` means preview fails, and no `utkast` means replying fails. Check every endpoint in M1, and build what is missing in eux-neessi as part of the migration.
- **Data the legacy endpoint returned and the DTO drops** (e.g. fields the UI shows but the DTO lacks). Treat every legacy-only field in M2 as an explicit decision.
- `sedsThatCanBeResendAfterUpdate` (`['H001']`), `SedTypesWithEUEFTAOnlyAddress` and the `ytterligereInfo` list in `SEDEdit.tsx` keep working by SED code. Check them, but they rarely need to change.
