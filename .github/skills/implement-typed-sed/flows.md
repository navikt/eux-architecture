# The three creation flows

Typed endpoints in eux-neessi. The frontend calls `/api/v1/...`, and the BFF proxies it to the same path.

| Frontend constant (`src/constants/urls.ts`) | eux-neessi endpoint | Service method |
|---|---|---|
| `API_SED_EDIT_BY_TYPE_URL` | `GET /api/v1/rinasaker/{id}/{sed}/{sedId}` | `hent{Sed}` |
| `API_SED_CREATE_BY_TYPE_URL` | `POST /api/v1/rinasaker/{id}/{sed}` | `opprett{Sed}` |
| `API_SED_UPDATE_BY_TYPE_URL` | `PUT /api/v1/rinasaker/{id}/{sed}/{sedId}` | `oppdater{Sed}` |
| `API_SED_DELETE_BY_TYPE_URL` | `DELETE /api/v1/rinasaker/{id}/{sed}/{sedId}` → 204 | `slett{Sed}` |
| `API_SED_PREVIEW_BY_TYPE_URL` | `POST /api/v1/rinasaker/{id}/{sed}/pdf` (body = DTO) | `visSedSomPdf` |
| `API_SED_DRAFT_BY_TYPE_URL` | `GET /api/v1/rinasaker/{id}/{sed}/utkast/{parentSedId}?parentSedType=…` | `lagUtkast` (svarsed only) |

Sending, attachments and case creation stay on the legacy endpoints for every flow.

`SEDEdit.tsx` `saveReplySed` runs `cleanReplySed`, then `validateSEDEdit`. It then calls `updateSed` (PUT) if `replySed.sed.sedId` is set, and `createSed` (POST) otherwise.

## a) First SED in a new case — `forste-sed` (e.g. H001, U007, U009)

1. **Frontend** `src/pages/SvarSed/SEDNew.tsx`: the user picks sektor, BUC, SED and mottakere. `createSak` sends a legacy `POST /rina/sak/sed`.
2. **Backend** `RinaSakController.opprettNySakIRina`:
   - `RinaFacade.opprettRinasakMedSedOgEvFagsak` creates the case.
   - `PreutfyllNavSedService.preutfyllAclSed` builds a generic prefill (person from PDL, `pin`, `eessisak`, receiver).
   - `EuxRinaApiClient.opprettRinasakMedSed` sends the case and SED to eux-rina-api.
   - It returns `{sakId, sedId, sakUrl}`.

   **The SED already exists in RINA at this point.**
3. The **"Fyll ut SED"** button is enabled when the SED is in `ALLOWED_TO_FILL_OUT` (admin and normal). `fillOutSed` then calls `src/actions/sak.ts` `editSed`, which does a **typed GET** and dispatches `SAK_FILLOUTINFO_*`. The app navigates to `/svarsed/edit/sak/{sakId}/sed/{sedId}`.
4. Saving uses **PUT** (`updateSed`), because `sedId` exists.

**Backend requirement:** `{Sed}Acl` must deserialize the generic prefill (`nav.bruker.person`, `pin`, `eessisak`). Only `hent` and `oppdater` are used in this flow, but implement all endpoints.

Frontend lists: `ALLOWED_TO_FILL_OUT` and `ALLOWED_SED_EDIT_AND_UPDATE`.

U-SEDs that restrict addresses to EU/EFTA belong in `SedTypesWithEUEFTAOnlyAddress` (U007, U009).

**References:**

- U009: minimal and the cleanest example. Frontend PR navikt/eux-web-app#721, backend navikt/eux-neessi#740 / navikt/eux-neessi#742.
- U007: complex, with `InstitutionSelector` and a kompetentLand address. Frontend navikt/eux-web-app#731, backend navikt/eux-neessi#744.
- H001: the H family. Frontend navikt/eux-web-app#687, backend navikt/eux-neessi#722.

## b) Svarsed — reply to a received SED (e.g. H002, H006, U008, X013)

1. **Frontend** `src/applications/SvarSed/Sak/SEDPanel.tsx`: the reply button is shown when `sed.svarsedType` is in the received SED's `sedHandlinger` **and** in `ALLOWED_SED_HANDLINGER`.
2. `replyToSed(sed, sak)` calls the **typed DRAFT GET** `…/{svarsed}/utkast/{parentSedId}?parentSedType=…`.
3. **Backend** `lagUtkast`:
   - validates the parent type (wrong type → 400)
   - runs `transponer(parentAcl)`, which copies the person, version and **only foreign** `eessisak`
   - looks up PDL
   - sets `svarPaaSedId` through `toBuilder` (strict variant)
   - writes the audit log
4. `SVARSED_REPLYTOSED_SUCCESS` sets `replySed` with `sed: undefined`. For the U007…U013 family it also adds NAV's own `lokaleSaksnumre`. The app enters edit mode.
5. The first save has no `sedId`, so it is a **POST** (`createSed`). `SVARSED_SED_CREATE_SUCCESS` stores the `sedId`. Later saves use PUT.
6. **Backend** `opprett{Sed}`:
   - **Strict** (H006, H021, U008, X002–X004, X013): requires `svarPaaSedId` (null or blank → 400), validates the parent again, then calls `opprettSedRelatertTilSed(lagJsonString(acl), rinaSakId, parentSedId)`.
   - **Prefill-only** (H002 from H001, U002 from U001): calls ordinary `opprettSedIRinasak`. There is no parent link.

Frontend lists: `ALLOWED_SED_HANDLINGER` and `ALLOWED_SED_EDIT_AND_UPDATE`. A svarsed is **not** added to `ALLOWED_TO_FILL_OUT` or `ALLOWED_SAKSHANDLINGER`.

**Mock:** in `src/mocks/svarsed/saks.ts`, add a **received parent SED** with `svarsedType: 'Xnnn'`, `svarsedDisplay`, and `sedHandlinger: ['Xnnn', 'Read']`.

**References:**

- U008: newest, strict, full tests. Backend navikt/eux-neessi#751, frontend navikt/eux-web-app#766.
- H006: strict, H family.
- H002: prefill-only. Frontend navikt/eux-web-app#687, backend navikt/eux-neessi#723.

## c) Sakshandling — action on an existing case (e.g. U007, U009, U010, U013, X005, H003)

1. **Frontend** `src/applications/SvarSed/Sakshandlinger/Sakshandlinger.tsx`: the SED must be in `ALLOWED_SAKSHANDLINGER` **and** in RINA's `sak.sakshandlinger`. Other actions are shown disabled under "Handlinger tilgjengelig i RINA".
2. The creator action is chosen by prefix: `X*` → `createXSed`, `H*` → `createHSed`, `U*` → `createUSed`, `F026`/`F027` → `createFSed`, `F002` → `createF002Sed`.
   - These are **redux-only** and make no backend call. `HSED_` / `USED_` / `XSED_CREATE` build the reply with `createReplySedTemplate(sak, sedType)`, and the app navigates to `/svarsed/edit/sak/{sakId}/sed/new`.
   - A **new prefix** needs a new action and reducer case. `createUSed` was added for U013 (`6ea180ee`).
3. The first save is a **POST** `createSed`. The backend calls `opprettSedIRinasak(acl, rinaSakId)` and returns `SedResponseDto`. Later saves use PUT. Preview uses `/pdf`.
4. There is no `lagUtkast` and no parent validation. `USED_CREATE` does **not** pre-fill `lokaleSaksnumre`, so the user enters them.

Label: `sakshandlinger:<SED>`, with fallback `sakshandlinger:opprett` = "Opprett {{SED}}".

Frontend lists: `ALLOWED_SAKSHANDLINGER` and `ALLOWED_SED_EDIT_AND_UPDATE`.

**Mock:** add `'Xnnn'` to the `sakshandlinger` of a case in `src/mocks/svarsed/saks.ts`.

**References:**

- U010: frontend navikt/eux-web-app#713, backend navikt/eux-neessi#734.
- U013: introduced `createUSed` and `validationValue`. Frontend navikt/eux-web-app#663, backend navikt/eux-neessi#720.
- X005 / H003 / H005: the X and H families.

## Combined flows

A SED can be both a first SED and a sakshandling (U007, U009, H001). Register it in the lists for **both** flows. The backend endpoints are identical.
