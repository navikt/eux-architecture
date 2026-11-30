# Lessons learned — Typed SED history

## Timeline (summary)

| When | Frontend (eux-web-app) | Backend (eux-neessi) |
|---|---|---|
| 2026-03 | navikt/eux-web-app#389 **H120** introduces `usesTypedSedApi` and the `/v1/rinasaker/{id}/{sedType}` URLs. navikt/eux-web-app#401 H065. | navikt/eux-neessi#622 H120 (first typed SED). navikt/eux-neessi#628 H065. |
| 2026-04 | navikt/eux-web-app#428 `stripInternalProps` on create/update. navikt/eux-web-app#502 typed preview `/pdf`. | navikt/eux-neessi#651 refactor: PDL before DTO, no `toBuilder`. navikt/eux-neessi#654–#659: PDF endpoints added afterwards. |
| 2026-05/06 | H021, X002–X007, X013. navikt/eux-web-app#598 `checkValidDateFormat`. navikt/eux-web-app#647 strip on preview. | navikt/eux-neessi#648 H021 (first svarsed, old skill). X002 reverted and relanded (navikt/eux-neessi#662). X003–X007, X013. `e692a2e1`: `lag` prefix, schema section numbers. |
| 2026-07/08 | navikt/eux-web-app#614 H070, navikt/eux-web-app#622 H003/H005/H006, navikt/eux-web-app#657 one `.d.ts` per H-SED. | H003, H005, H006, H070. navikt/eux-neessi#718 renames `*EuxRinaApiDto` → **`*Acl`**. |
| 2026-09 | navikt/eux-web-app#663 **U013** (first U-SED, `createUSed`, `validationValue`). navikt/eux-web-app#687 H001/H002. navikt/eux-web-app#704 X013 restored. | navikt/eux-neessi#720 U013. navikt/eux-neessi#722, navikt/eux-neessi#723 H001/H002. |
| 2026-10/11 | navikt/eux-web-app#713 U010, navikt/eux-web-app#721 U009, navikt/eux-web-app#731 U007, navikt/eux-web-app#764 U010 cleanup, navikt/eux-web-app#766 U008 (open). | navikt/eux-neessi#734 U010, navikt/eux-neessi#740 U009, navikt/eux-neessi#744 U007, navikt/eux-neessi#748 U001, navikt/eux-neessi#753 U002, navikt/eux-neessi#751 U008 (+ U010 field renames). |

## Mistakes that have been fixed before — do not repeat

### Contract and DTO

1. **Field names invented or mistyped in the ACL record** silently drop data: RINA accepts the payload and the field just disappears (e.g. `etternavnVedFoedsel` vs `etternavnvedfoedsel`). → Copy the names from the real `-NAV.json` fixture and keep the **JSON round-trip test**.
2. **Code values that don't match the kodeverk.**
   - X003 had invented reason codes (navikt/eux-neessi#679).
   - X004 had the same problem (navikt/eux-neessi#681).
   - H070 document codes were mapped wrongly (`4ef4e8c2`).
   - H065 had no `allowableValues` at all (navikt/eux-neessi#631).

   → Copy `allowableValues` from the eux-rina-api kodeverk and use the same values in the frontend option lists.
3. **A single value was modelled where RINA sends a list.**
   - H001 `status.id` / `personensstatus` were changed from `String` to `List<String>` (navikt/eux-neessi#726).
   - U008 needed `ACCEPT_SINGLE_VALUE_AS_ARRAY`.
4. **Custom value transformations.**
   - H120 mapped kjønn values (removed in navikt/eux-neessi#624).
   - U008 normalised blank strings to null (removed in `2bd1817c`).

   → Pass values through unchanged.
5. **DTO shape not aligned with shared frontend components.**
   - H120 used a single `bostedsadresse` object; changed to `adresser: [{type}]`.
   - H070 had to be flattened and extend `BaseReplySed` (navikt/eux-neessi#692; frontend `c839a7aa`, `923e8b2b`).
   - The U007 DTO was re-modelled (`4e8cd5fa`).
   - The H001/H002 DTO was changed after QA (`3cc0a0c5`).

   → Design the DTO around the existing shared sections and types.
6. **Duplicated fields.** U013 had birth names both in `personInfo` and in `pinMangler` (navikt/eux-neessi#743).
7. **Naming.**
   - U010 `lokaleSaksnummer` → `lokaleSaksnumre` (`ddb86bb1`).
   - Mappers `tilDto` → `lagXnnnDto` (`e692a2e1`).
   - `EuxRinaApiDto` → `Acl` (navikt/eux-neessi#718).
8. **Backend and frontend renamed at different times.** navikt/eux-neessi#751 renamed the U010 fields `omstendigheter` / `andreOmstendigheter` to `hendelser` / `andreHendelser` on main. The frontend rename is still only on the open navikt/eux-web-app#766. Spring ignores unknown properties, so U010 data is dropped until both are deployed. → Rename in both repos as part of the same work, and flag it in the report.
9. **A "parent subset" DTO for svarsed** duplicated the parent record (`84a3a94b`). → Reuse the parent's full `{Parent}Acl`.
10. **Rebuilding the DTO with `toBuilder`** just to add `adressebeskyttelsesgrad` (navikt/eux-neessi#651). → Fetch the grade first, then call `lagXnnnDto(acl, grad)`.

### Endpoints

11. **The PDF endpoint was forgotten** and added later for H065/H120 (navikt/eux-neessi#654–#659) and H021 (navikt/eux-neessi#747). → Implement all endpoints at once.
12. **Partial contract landed, then reverted.** X002 was reverted (`7562a578`) and relanded (navikt/eux-neessi#662). → Deliver the backend and frontend contract complete.

### Frontend registration

13. **Entries lost from the one-line lists in a merge.** A conflict resolution dropped X013 from `usesTypedSedApi`, `isPreviewableSed` and the allowed lists. It was restored in navikt/eux-web-app#704. The test didn't catch it because `sed.test.ts` has never listed X013. → Add the code to `sed.test.ts`, and re-run the grep self-check after any rebase or merge.
14. **Forgotten allowed lists or creator action**, fixed in follow-up commits during U013 (navikt/eux-web-app#663):
    - `d3f78698` added `ALLOWED_SAKSHANDLINGER`
    - `b80d459d` added `ALLOWED_SED_EDIT_AND_UPDATE`
    - `6ea180ee` added `createUSed`

    → Use the per-flow list table in `frontend.md`, and always update both the `ADMIN_` and the normal variant.
15. **Generic sections leaking in through the `type: 'U'` prefix match** (e.g. `referanseperiode`). → Exclude the SED in the `SEDEdit` `condition` **and** in `mainValidation`.
16. **Menu value and validation key out of sync**: `adresseH120` → `adresseEnkel` (`3209175f`, `2d5b1148`). → The validation key is `svarsed-${personID}-<value>`. Use `validationValue` when they differ.

### Data sent to RINA

17. **Empty strings or arrays break the RINA XSD** (H065 `85c555d6`; U010 navikt/eux-web-app#764 `cleanReplySed`). → Setters use `value.trim() || undefined`. Clear dependent fields with `undefined` when a controlling radio changes. Add a `cleanReplySed` rule for optional text arrays. On the backend, use `@JsonInclude(NON_EMPTY)` everywhere and return null instead of empty structures.
18. **Internal props leaking to the backend** (`__index`, `__type`, `__landkode`). Fixed in navikt/eux-web-app#428 and navikt/eux-web-app#647. → Already handled by `stripInternalProps`. Do not bypass the generic actions. Validation must `_.cloneDeep` the data instead of mutating the store.
19. **Missing date-format validation** (navikt/eux-web-app#598). → Use `checkValidDateFormat` on every date.
20. **Optional vs required mix-ups** (H070 address `04d7e819`). U009 reuses `validateAdresse` with `optional: true`. → Take required/optional from the SED specification.

### Text and tests

21. **Labels corrected after QA** (`9111a2de`, `b70ac5a3`, many H005 fixes). → Every field needs both the `label:<sed>-<field>` key and the `label:<sed>-<field>-field` key.
22. **Mock option values not matching the component option values** (navikt/eux-web-app#385, `86f38a6b`, `b1ad0e1c`).
23. **Validation read props instead of the store** (`4c0d4a12`). → Read `countryCodes` / `cdmVersjon` with `store.getState().app`, and mock `store` in `mainValidation.test.ts`.

### Migrations from the legacy API

24. **H065 (navikt/eux-web-app#401) and H001/H002 (navikt/eux-web-app#687)** were existing legacy SEDs moved to the typed API. The flat legacy paths moved under the DTO structure (e.g. `anmodning` → `bruker.anmodning`).
    - The shared sections `Anmodning`, `AnmodningOmAdresse`, `SvarPåForespørsel` and `YtterligereInfoBruker` had their paths updated.
    - The journalføring actions (`createH001`, `createH001SedInRina`), which posted to the legacy URLs, were switched.
    - `reducers/journalfoering.ts` was changed to build the DTO shape.
    - #687 added component tests for the new read/write paths, and a test asserting that other SEDs keep the legacy endpoints.

    → Follow [`migration.md`](migration.md), and migrate a parent and its reply together when they share sections.
25. **Typed backend endpoints without frontend use** (U001, U002) show that the backend can be ahead of the frontend. More often the backend is missing and must be built as part of the migration. → In a migration, check for `XnnnController` first: build it if it is missing, and complete it if it exists. The DTO may differ from the legacy shape. The UI (components, fields, behaviour) must stay the same; only the paths adapt.
