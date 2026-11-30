# Frontend — eux-web-app (Typed SED Pattern)

Stack:

- React 19, TypeScript, Vite, Aksel 8 (`@navikt/ds-react`), i18next, Jest. The package manager is **npm**.
- Redux uses classic action-type constants (`src/constants/actionTypes.ts`) with switch reducers. It does **not** use RTK slices.
- HTTP goes through `call()` from `@navikt/fetch`.
- Form state is a single `replySed` object in `state.svarsed.replySed`, changed with `updateReplySed('dot.path', value)`.
- Validation state is `state.validation.status`, keyed by namespaced ids.

**You do not need to change `src/actions/` or `src/constants/urls.ts` for a new typed SED.** `createSed`, `updateSed`, `getPreviewFile`, `editSed`, `replyToSed` and `deleteSed` in `src/actions/svarsed.ts` already branch on `usesTypedSedApi(sedType)` and call the generic `/v1/rinasaker/{id}/{sedtype}…` URLs, with the SED type in lowercase. There are two exceptions:

- A **new SED prefix** in Sakshandlinger needs a new `create<P>Sed` action and reducer case (`createUSed` was added for U013).
- In a **migration**, SED-specific actions outside the generic ones (e.g. journalføring for H001) must be switched to the typed URLs. See [`migration.md`](migration.md).

In a migration, most of the checklist below already exists. Update it to the DTO shape rather than duplicating it.

## Checklist — every SED

| # | File | What to do |
|---|---|---|
| 1 | `src/declarations/<sed>.d.ts` (e.g. `u009.d.ts`) | `export interface XnnnSed extends BaseReplySed { … }`. Copy the field names **exactly** from the backend `XnnnDto`. Reuse shared types from `declarations/u.d.ts` / `h.d.ts` (`Person`, `LokaltSaksnummer`, …). Add `svarPaaSedId?: string` for a strict svarsed. |
| 2 | `src/declarations/sed.d.ts` | Add to the `ReplySed` union **and** to `SedTypes`. |
| 3 | `src/declarations/types.d.ts` | Add to `SedAction`. |
| 4 | `src/utils/sed.ts` | Add `isXnnnSed`. Add the code to `isPreviewableSed` **and** `usesTypedSedApi`. Add a `cleanReplySed` rule if the form has optional text areas or arrays that can be left empty. |
| 5 | `src/utils/sed.test.ts` | Add the code to the typed `it.each` list. X013 is currently missing; add it as well. |
| 6 | `src/utils/allowedFeatures.ts` | Add the code to **both** the `ADMIN_*` list and the normal list for every relevant feature (see the table below). |
| 7 | `src/applications/SvarSed/<Section>/<Section>.tsx` + `validation.ts` (+ `validation.test.ts`) | One folder per form section. **Reuse existing sections first:** `LokaleSaksnumre`, `Registrering`, `Adresse`, `Personopplysninger`, `Nasjonaliteter`, `Kontaktinformasjon`, `InstitusjonDagpenger`, `Hendelser`, …. Use the `options` prop instead of copying a component. |
| 8 | `src/pages/SvarSed/SEDEdit.tsx` | Import the section and `isXnnnSed`. Add `forms` entries to the twolevel `MainForm`. Exclude the SED from generic sections that prefix-match (see the pitfalls below). Add it to the hard-coded `isF001Sed(...) \|\| …` list that controls the root `ytterligereInfo` TextArea if needed. Add bottom blocks (e.g. `AndreHendelser`). |
| 9 | `src/pages/SvarSed/mainValidation.ts` | In `validateMainForm`, add `performValidation` calls with keys **`svarsed-${personID}-<form value>`**. These must equal the `value` of the form entry, or the form's `validationValue` if set. Add any bottom-block validation in `validateSEDEdit`. Gate the validation with the **same** conditions as the forms. Read `countryCodes` / `cdmVersjon` from `store.getState().app`, not from props. |
| 10 | `src/reducers/svarsed.ts` | U-SEDs in the U007…U013 family: add the code to the `lokaleSaksnumre` pre-fill in `SVARSED_REPLYTOSED_SUCCESS`. Note that `USED_CREATE` (sakshandling) does **not** pre-fill this. |
| 11 | Mocks | `src/mocks/seds/<sed>.json`. Register it in `src/mocks/svarsed/replySed.ts`; this is required for compilation because the type is `{[k in SedTypes]: ReplySed}`. Add a case or `sedListe` entry in `src/mocks/svarsed/saks.ts` (see the flows). |
| 12 | i18n `public/locales/nb/` (only `nb`) | `buc.json` (SED title). `el.json` (`option-mainform-<value>` plus option lists). `label.json` (`<sed>-<field>` **and** `<sed>-<field>-field`; the latter is used inside "du må fylle ut {{type}}"). `validation.json`, `message.json`. `sakshandlinger.json` only if the fallback `"opprett": "Opprett {{SED}}"` isn't enough. |
| 13 | Tests | `src/utils/sed.test.ts`, `src/pages/SvarSed/mainValidation.test.ts`, the section `validation.test.ts` files, and `src/reducers/svarsed.test.ts` if the reducer changed. |
| 14 | `package.json` | Bump `version`; every SED change does this. |

### `allowedFeatures.ts`: which lists, per flow

| List (`ADMIN_X` **and** `X`) | Controls | First SED | Svarsed | Sakshandling |
|---|---|:-:|:-:|:-:|
| `ALLOWED_TO_FILL_OUT` | "Fyll ut SED" after creating a case (`SEDNew.tsx`) | ✅ | | |
| `ALLOWED_SAKSHANDLINGER` | Case action buttons (`Sakshandlinger.tsx`) | (✅ if also a sakshandling) | | ✅ |
| `ALLOWED_SED_HANDLINGER` | Reply button on a received SED (`SEDPanel.tsx`) | | ✅ | |
| `ALLOWED_SED_EDIT_AND_UPDATE` | Edit/update an existing SED (`SEDPanel.tsx`) | ✅ | ✅ | ✅ |

## Patterns

### Form section component

```tsx
const mapState = (state: State): MainFormSelector => ({ validation: state.validation.status })

const Eksport: React.FC<MainFormProps> = ({ label, parentNamespace, replySed, updateReplySed }) => {
  const { validation } = useAppSelector(mapState)
  const { t } = useTranslation()
  const dispatch = useAppDispatch()
  const namespace = `${parentNamespace}-eksport`              // suffix must equal the form `value`
  const sed = replySed as U008Sed

  useUnmount(() => {
    const clonedValidation = _.cloneDeep(validation)
    performValidation<ValidationEksportProps>(clonedValidation, namespace, validateEksport, { replySed: sed }, true)
    dispatch(setValidation(clonedValidation))
  })

  const setDato = (felt: 'sisteMuligeSluttdato' | 'estimertSluttdato', dato: string) => {
    dispatch(updateReplySed(`eksportperiode.${felt}`, dato.trim() || undefined))   // never send ''
    if (validation[`${namespace}-${felt}`]) dispatch(resetValidation(`${namespace}-${felt}`))
  }

  return (
    <Box padding="space-16">
      <VStack gap="space-16">
        <Heading size="small">{label}</Heading>
        <RadioGroup id={`${namespace}-erInnvilgetEksport`} legend={t('label:u008-er-innvilget-eksport')}
          error={validation[`${namespace}-erInnvilgetEksport`]?.feilmelding} …>…</RadioGroup>
        <DateField namespace={namespace} id="sisteMuligeSluttdato" … />
      </VStack>
    </Box>
  )
}
```

- Use Aksel components and `space-*` tokens. Text comes from `t(...)`.
- When a controlling radio flips (e.g. to `nei`), clear the dependent data with `updateReplySed(path, undefined)` and call `resetValidation([...keys])`.

### Section validation

```ts
export const validateEksport = (v: Validation, namespace: string, { replySed }: ValidationEksportProps): boolean => {
  const sed = replySed as U008Sed
  const hasErrors: Array<boolean> = [
    checkIfNotEmpty(v, { needle: sed.erInnvilgetEksport, id: `${namespace}-erInnvilgetEksport`,
      message: 'validation:du-maa-fylle-ut', extra: { type: i18n.t('label:u008-er-innvilget-eksport-field') } })
  ]
  if (sed.erInnvilgetEksport === 'ja') {
    hasErrors.push(checkValidDateFormat(v, { needle: sed.eksportperiode?.sisteMuligeSluttdato,
      id: `${namespace}-sisteMuligeSluttdato`, message: 'validation:invalidDateFormat' }))
  }
  return hasErrors.some(Boolean)
}
```

Always pair date fields with `checkValidDateFormat`. Optional fields still need format and length checks.

### Registering forms in `SEDEdit.tsx`

```tsx
{ label: t('el:option-mainform-referanseperiode'), value: 'referanseperiode', component: Referanseperiode, type: 'U',
  condition: () => !isU007Sed(replySed) && !isU009Sed(replySed) && !isU010Sed(replySed) && !isU013Sed(replySed) },
{ label: t('el:option-mainform-lokalesaksnumre'), value: 'lokalesaksnumre', component: LokaleSaksnumre, type: ['U007','U009','U010','U013'] },
{ label: t('el:option-mainform-sisteadresseikompetentland'), value: 'sisteadresseikompetentland', component: Adresse, type: 'U007',
  options: { target: 'kompetentLand.bruker.adresse', countryCodeListName: 'euEftaLand', required: true } },
{ label: t('el:option-mainform-eksport'), value: 'eksport', component: Eksport, type: 'U008' },
{ label: t('el:option-mainform-hendelser'), value: 'hendelser', component: Hendelser, type: ['U008','U010'],
  condition: () => !isU008Sed(replySed) || (replySed as U008Sed).erInnvilgetEksport === 'ja' },
```

Use `validationValue` when the menu `value` differs from the validation key (introduced for U013).

### Pitfalls specific to wiring

- **`type: 'U'` is a prefix match** (`sedType.startsWith(type)`). A new U-SED automatically gets every generic U section, such as `referanseperiode`. Exclude it in **both** places: the form `condition` in `SEDEdit.tsx` and the matching negative check in `mainValidation.ts`. The same applies to `'H'` and `'X'`.
- Mock data option values must match the component option values.
- If you generalise an existing section (e.g. U010 `Omstendigheter` → shared `Hendelser`), the existing SED's DTO field names change too. Update its backend DTO in the same work, or it breaks silently because unknown JSON properties are ignored.

## Final self-check (mandatory)

Compare the registration footprint of the new SED with a sibling of the same flow:

```bash
git grep -n -E "'Xnnn'|\"Xnnn\"|isXnnnSed|XnnnSed|xnnn-" -- src public | cut -d: -f1 | sort | uniq -c
git grep -n -E "'U009'|\"U009\"|isU009Sed|U009Sed|u009-" -- src public | cut -d: -f1 | sort | uniq -c
```

Every file the sibling appears in should also contain the new SED, unless there is a reason it shouldn't. Then run:

```bash
npm run typecheck && npm test && npm run build
```

There is no lint script; ESLint was removed. Coverage target: 90% overall, 100% for `src/actions` if you change actions.
