# Backend — eux-neessi (Typed SED Pattern)

Source of truth: `src/main/java/no/nav/eux/neessi/restapi/sed/package-info.java`. Note: it names `oppdaterEksisterendeSedIRina` and an `Object` overload of `opprettSedRelatertTilSed`. **Neither exists.** Use the real methods listed below.

The project has a single Maven module, all under `src/main/java/no/nav/eux/neessi/`. Java records, Lombok `@Builder`, JSpecify, springdoc (code-first OpenAPI; **no** OpenAPI spec and no codegen). There is no backend SED registry, enum or config to update. Controllers are picked up by component scan.

> The older eux-neessi skill `.github/skills/new-typed-sed/SKILL.md` is **outdated**. It uses `EuxRinaApiDto` naming and `tilDto` / `tilEuxRinaApiDto`. Do not follow it on those points.

## Files per new SED `Xnnn`

| File | Purpose |
|---|---|
| `restapi/sed/XnnnController.java` | REST endpoints |
| `restapi/sed/dto/XnnnDto.java` | Frontend contract (Norwegian camelCase), nested `…Dto` records |
| `service/sed/XnnnService.java` | Orchestration, DTO ⇄ ACL mapping, PDL lookup, audit |
| `integration/eux/rina/dto/XnnnAcl.java` | Exact mirror of the NavSed JSON (lowercase fields), nested `…Acl` records |
| `src/test/java/no/nav/eux/neessi/service/sed/XnnnServiceTest.java` | Mapping, round-trip and create tests |
| `src/test/resources/json/xnnnNavSed.json` | Real fixture from eux-rina-api `src/test/resources/v44/<domain>/Xnnn-NAV.json` |
| `restapi/sed/package-info.java` | Add `@see …XnnnController` |
| svarsed only: `integration/eux/rina/dto/{Parent}Acl.java` | Only if the parent has no Acl yet. Reuse the parent's full Acl record. Do **not** create a `…ParentAcl` subset. |

Shared, do not modify:

- `SedResponseDto(sakId, sedId, sakUrl)`
- `MdcSetup.MDC_SETUP`
- `SedService.lagJsonString(T)`
- `EuxRinaApiClient`
- `PdlService.hentAdressebeskyttelsesgrad`
- `AuditService` with `AuditMeldinger.OPPSLAG_SED`

**Best templates on main:**

- regular SED: **U009 / U010** (U family), **H003 / H005** (H family), **X005** (small X SED)
- strict svarsed: **U008** (newest), **H006**
- prefill-only svarsed: **H002**, **U002**

Avoid copying naming from H120, H065, H021, H070 or X001–X013. They use legacy `EuxRinaApiDto` / `EuxRinaApiAcl` names.

## Naming

- Classes: `XnnnController`, `XnnnService`, `XnnnDto`, `XnnnAcl`.
- Nested records: `BrukerDto`, `PersonDto`, and `NavAcl`, `BrukerAcl`, `PersonAcl`.
- Mappers: **`lagXnnnDto(acl, adressebeskyttelsesgrad)`** and **`lagXnnnAcl(dto)`**, both package-private. Nested mappers are `lagBrukerDto`, `lagBrukerAcl`, ….
- Constant: `private static final String XNNN = "Xnnn";`
- Variables: `xnnnAcl`, `xnnnDto`.

## Controller

```java
@Tag(name = "U009", description = "REST API for U009 — <tittel>")
@Protected
@RestController
@RequestMapping(value = "/api/v1/rinasaker/{rinasakId}/u009", produces = APPLICATION_JSON_VALUE)
@RequiredArgsConstructor
@Slf4j
public class U009Controller {
    private final U009Service u009Service;

    @Operation(summary = "Henter en eksisterende U009 SED fra Rina")
    @GetMapping("/{sedId}")
    public U009Dto hentU009(@PathVariable String rinasakId, @PathVariable String sedId) {
        MDC_SETUP.rinasakId(rinasakId).sedId(sedId).sedType(U009);
        return u009Service.hentU009(rinasakId, sedId);
    }
    @PostMapping(path = "/pdf", produces = APPLICATION_PDF_VALUE)  public byte[] visSedUtkastSomPdf(@PathVariable String rinasakId, @RequestBody U009Dto dto) { … }
    @PostMapping                                                   public SedResponseDto opprettU009(@PathVariable String rinasakId, @RequestBody U009Dto dto) { … }
    @PutMapping("/{sedId}")                                        public SedResponseDto oppdaterU009(…) { … }
    @DeleteMapping("/{sedId}")                                     public ResponseEntity<Void> slettU009(…) { …; return ResponseEntity.noContent().build(); }
}
```

- **All five endpoints are mandatory from day one**, including `/pdf`. The PDF endpoint was forgotten in the past.
- `MDC_SETUP…` is the first line of every endpoint.
- Every method has `@Operation(summary)`.
- svarsed adds a sixth endpoint, `GET /utkast/{parentSedId}` → `lagUtkast`. It has `@ApiResponses` / `@ExampleObject`, including a 400 example; see `U008Controller`.

## ACL record (`XnnnAcl`)

```java
@Builder
@JsonInclude(JsonInclude.Include.NON_EMPTY)
public record U009Acl(String sed, @Nullable String sedGVer, @Nullable String sedVer,
                      @Nullable NavAcl nav, @Nullable DagpengerAcl dagpenger) {
    @Builder @JsonInclude(JsonInclude.Include.NON_EMPTY)
    public record PersonAcl(@Nullable String fornavn, @Nullable String etternavnvedfoedsel,
                            @Nullable List<PinAcl> pin, …) {}
    …
    public @Nullable String finnNorskFnr() { … first pin with landkode "NOR" … }
}
```

- The field names mirror the fixture **byte for byte**: lowercase, no separators (e.g. `etternavnvedfoedsel`, `grunnerforoverfoering`).
- Put `@JsonInclude(NON_EMPTY)` on **every** record, nested ones included. `lagJsonString` uses a plain `JsonMapper`, so without it nulls and empty objects are sent to RINA.
- Use `@JsonProperty` only when the RINA name is not a valid Java identifier (e.g. `H120Acl` maps `"anmodning_ikkemedisinskinformasjon"`).
- If RINA can send a single value where the schema has a list, use `@JsonFormat(with = JsonFormat.Feature.ACCEPT_SINGLE_VALUE_AS_ARRAY)` on that field (see `U008Acl`). Use `List<String>` wherever the fixture or schema has an array.

## Frontend DTO (`XnnnDto`)

```java
@Builder                                  // svarsed: @Builder(toBuilder = true)
@JsonInclude(JsonInclude.Include.NON_EMPTY)
@Schema(description = "U009 — Melding om registrering - eksport (U_BUC_02)")
public record U009Dto(
    @Schema(description = "SED-type") String sedType,
    @Schema(description = "SED-versjon (sedGVer.sedVer)") String sedVersjon,
    @Schema(description = "1. Lokale saksnumre") List<EessisakDto> lokaleSaksnumre,
    @Schema(description = "2. Person") BrukerDto bruker,
    @Schema(description = "3.1. Registreringsdato", format = "date") String registreringsdato) { … }
```

- The top level must equal the frontend `ReplySed` shape: `sedType`, `sedVersjon`, `bruker`, ….
- The frontend sends the flat `replySed` minus `sak`, `sed` and `attachments`.
- svarsed adds `svarPaaSedId` when the reply is strict.
- `@Schema` descriptions are prefixed with the SED form section number (`"3.1. …"`).
- Code lists use `allowableValues = {...}`, copied **exactly** from the eux-rina-api kodeverk.
- Free text uses `maxLength`.
- Dates are `String` with `format = "date"`. Pass them through unchanged; do not convert.
- Reuse the established shared shapes and names:
  - person: `fornavn`, `etternavn`, `foedselsdato`, `kjoenn`, `pin`
  - `adresser: [{…, type}]`
  - birth names (`etternavnVedFoedsel` / `fornavnVedFoedsel`) only once (in `pinMangler` when that section exists)
  - plural lists (`lokaleSaksnumre`)
- `@Nullable` is inconsistent on main: U009/U010/U013 omit it, U008/H001/H005 use it. Follow the reference SED you copy.

## Service

```java
@Service @RequiredArgsConstructor @Slf4j
public class U009Service {
    private final EuxRinaApiClient euxRinaApiClient;
    private final PdlService pdlService;
    private final AuditService auditService;

    public U009Dto hentU009(String rinaSakId, String sedId) {
        var u009Acl = euxRinaApiClient.hentSed(rinaSakId, sedId, U009Acl.class);
        var grad = hentAdressebeskyttelsesgrad(u009Acl.finnNorskFnr());     // fetch first, then build the DTO once
        var dto = lagU009Dto(u009Acl, grad);
        auditLogg(dto);                                                    // 11-digit PINs → OPPSLAG_SED
        return dto;
    }
    public byte[] visSedSomPdf(U009Dto dto) { return euxRinaApiClient.bestillPdf(lagJsonString(lagU009Acl(dto))); }
    public SedResponseDto opprettU009(String rinaSakId, U009Dto dto) {
        String sedId = euxRinaApiClient.opprettSedIRinasak(lagU009Acl(dto), rinaSakId);
        MDC_SETUP.rinasakId(rinaSakId).sedId(sedId).sedType(U009);
        log.info("U009 opprettet i Rina");
        return new SedResponseDto(rinaSakId, sedId, euxRinaApiClient.getLenkeTilRinaSakSed(rinaSakId, sedId));
    }
    public SedResponseDto oppdaterU009(String rinaSakId, String sedId, U009Dto dto) {
        euxRinaApiClient.endreEksisterendeSedIRina(lagJsonString(lagU009Acl(dto)), rinaSakId, sedId);
        log.info("U009 endret i Rina");
        return new SedResponseDto(rinaSakId, sedId, euxRinaApiClient.getLenkeTilRinaSakSed(rinaSakId, sedId));
    }
    public void slettU009(String rinaSakId, String sedId) { euxRinaApiClient.deleteSed(rinaSakId, sedId); log.info("U009 slettet i Rina"); }

    U009Dto lagU009Dto(U009Acl acl, @Nullable String adressebeskyttelsesgrad) { … }
    U009Acl lagU009Acl(U009Dto dto) {
        return U009Acl.builder().sed(U009).sedGVer(lagSedGVer(dto.sedVersjon())).sedVer(lagSedVer(dto.sedVersjon())) … .build();
    }
}
```

**Mapping rules:**

- Every nested `lagXxxDto` / `lagXxxAcl` returns `null` when all its inputs are null. Never produce empty structures.
- Lists: `.stream().map(…).toList()`. Return `null` for empty input, using `listeEllerNull`.
- **Pass values through unchanged.** Do not translate code values (e.g. kjønn `M`/`K`/`U`), do not normalise blank strings, and do not reformat dates.
- `sedVersjon` `"4.4"` maps to `sedGVer="4"` and `sedVer="4"`.
- The helpers `tilSedVersjon`, `lagSedGVer`, `lagSedVer` and `listeEllerNull` are **private in each service** and are not shared. Copy them from the reference service. Only `SedService.lagJsonString` is shared, via a static import.
- `adressebeskyttelsesgrad` goes into the person DTO. PDL failures are logged as a warning and swallowed.
- Do **not** rebuild the DTO with `toBuilder` just to add `adressebeskyttelsesgrad`. Use `toBuilder` only to set `svarPaaSedId` in `lagUtkast`.

### svarsed extras (strict, as in U008)

```java
public U008Dto lagUtkast(String rinaSakId, String u007SedId) {
    var u007Acl = hentOgValiderU007(rinaSakId, u007SedId);               // sed != "U007" → ResponseStatusException(BAD_REQUEST)
    var grad = hentAdressebeskyttelsesgrad(u007Acl.finnNorskFnr());
    var dto = transponer(u007Acl, grad).toBuilder().svarPaaSedId(u007SedId).build();
    auditLogg(dto);
    return dto;
}
public SedResponseDto opprettU008(String rinaSakId, U008Dto dto) {
    var u007SedId = dto.svarPaaSedId();
    if (u007SedId == null || u007SedId.isBlank()) throw new ResponseStatusException(BAD_REQUEST, "svarPaaSedId må være satt");
    hentOgValiderU007(rinaSakId, u007SedId);
    var sedInfo = euxRinaApiClient.opprettSedRelatertTilSed(lagJsonString(lagU008Acl(dto)), rinaSakId, u007SedId);
    …
}
```

- `transponer(parentAcl, grad)` copies the person, the version and **only foreign** `eessisak` entries (`!"NOR".equals(landkode)`). The frontend adds NAV's own case number.
- The backend ignores the `parentSedType` query parameter. Validate the parent type inside the service instead.
- **Prefill-only** (H002, U002): `lagUtkast` / `transponer` work as above, but `opprett` uses ordinary `opprettSedIRinasak`. There is no `svarPaaSedId` check. Document this in `package-info.java`.

### EuxRinaApiClient methods (real names)

| Method | eux-rina-api call |
|---|---|
| `hentSed(rinaSakId, sedId, XnnnAcl.class)` | `GET /cpi/buc/{id}/sed/{sedId}?domene=nav` |
| `opprettSedIRinasak(Object acl, rinaSakId)` (there is also a `String` overload) | `POST /cpi/buc/{id}/sed` |
| `opprettSedRelatertTilSed(String json, rinaSakId, parentSedId)` | `POST /cpi/buc/{id}/sed/{parentId}/sed` |
| `endreEksisterendeSedIRina(String json, rinaSakId, sedId)` | `PUT /cpi/buc/{id}/sed/{sedId}` |
| `deleteSed(rinaSakId, sedId)` | `DELETE /cpi/buc/{id}/sed/{sedId}` |
| `bestillPdf(String json)` | `POST /cpi/sed/pdf` |
| `getLenkeTilRinaSakSed(rinaSakId, sedId)` | deep link |

## Tests (`XnnnServiceTest`)

The tests are pure `@ExtendWith(MockitoExtension.class)`, with no Spring context:

- `@Mock EuxRinaApiClient`, `PdlService` and `AuditService`.
- `@InjectMocks XnnnService`.
- An ObjectMapper with `FAIL_ON_UNKNOWN_PROPERTIES=false`.

Test names use `hva_input_forventet`:

- `lagXnnnDto_xnnnAcl_alleVerdierOverfoeresTilDto`: read `json/xnnnNavSed.json` and assert every field.
- **`rundtur_xnnnNavJson_identiskJsonFoerOgEtter`**. This test is mandatory; it is the guard against silent data loss:
  ```java
  JsonNode foer  = om.readTree(xnnnAclJson);
  JsonNode etter = om.valueToTree(xnnnService.lagXnnnAcl(xnnnService.lagXnnnDto(om.readValue(xnnnAclJson, XnnnAcl.class), null)));
  assertThat(etter).isEqualTo(foer);
  ```
- `nullVerdierOverfoeresFraAclTilDto_…UtenTommeStrukturer` and `nullVerdierOverfoeresFraDtoTilAcl_…UtenTommeStrukturer`.
- `opprettXnnn_xnnnDto_sedIdNyopprettetSed`, using `when(euxRinaApiClient.opprettSedIRinasak(any(XnnnAcl.class), eq("rinasak-1")))`.
- Strict svarsed only (see `U008ServiceTest`):
  - `transponer_{parent}Acl_…Overfoeres`
  - `transponer_norskSaksnummerI{Parent}_filtreresBort`
  - `lagUtkast_parentSedErIkke{Parent}_exception`
  - `lagUtkast_{parent}_svarPaaSedIdSatt`
  - `opprettXnnn_svarPaaSedIdMangler_exception` (`@ParameterizedTest`, null and blank)
  - `opprettXnnn_parentSedErIkke{Parent}_exceptionUtenOpprettelse`
- Fields where RINA may send a single value: add a single-value-as-list test. Pass-through fields: add a `@ParameterizedTest` showing they are transferred unchanged.

The fixture must be the **real** eux-rina-api `-NAV.json`. Keep its æøå placeholder values; do not hand-craft one.

## Verify

```bash
mvn -q test -Dtest=XnnnServiceTest
```

This usually fails locally, because `no.nav.eux:parent-pom` lives in GitHub Packages and needs `read:packages`. When it does, report that and rely on CI.
