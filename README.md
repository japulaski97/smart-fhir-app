# My Vaccination Records

[Open the app](https://japulaski97.github.io/smart-fhir-app/) · [Source code](https://github.com/japulaski97/smart-fhir-app)

A student or other standalone user filling out a school or workplace form that requires an accurate listing of past immunizations prior to enrollment or onboarding. This app serves as a platform presenting an individual's immunization history in an organized and searchable fashion, while also functioning as a record of completed doses and progress within a vaccine series when that information from a data provider is available. Users can, for example, look up a flu shot date, check where the shot was given and copy a personal vaccination history. This demonstration uses synthetic records only.

## Launch instructions

1. Open **https://japulaski97.github.io/smart-fhir-app/** in a fresh browser tab. If a previous record is open, choose **Sign out** first.
2. Select **Sign in**. The app starts a **standalone patient launch** in the **SMART Health IT R4 sandbox**. All settings are built in. No separate launcher, registration or local installation is needed.
3. In **Patient Login**, open the patient list and explicitly select a synthetic patient with a vaccination history (check the record before recording your demo). Use the sandbox’s simulated login and select **Login**. Leave any prefilled demo password as supplied. Never enter real credentials.
4. Review the requested access and select **Approve**. The browser returns to **My Vaccination Records**. Look for the selected patient’s name, birth date and **Vaccination history**.
5. Choose a vaccine group with dated records, preferably **Influenza** if available, and find its latest dated entry. Expand **Copy vaccination history** and find the same date in **Text to copy**. The preview works even if your browser blocks automatic copying.
6. Optionally expand **Full patient summary** to try the separate sharing workflow described in requirement 6. Select **Sign out** when finished.

**Sandbox caution:** The SMART Health IT R4 sandbox is a dynamic, shared test environment. Synthetic patient options and available records can change between sessions, and several patients may return no Immunization records. Similar display names can correspond to distinct records. An empty result is not necessarily a failed request. If the selected record has no vaccinations, sign out and try another synthetic patient. For a demonstration, choose a patient with multiple dated vaccinations and, if available, a documented series. Use the dates and counts actually displayed. If a section fails to load, reload or start a new sign-in. The [health check](https://japulaski97.github.io/smart-fhir-app/health.html) only tests static hosting.

## Requirement 1 — Purpose and changes from the starter app

Students often have dates scattered across pediatric, pharmacy and primary care records. This app organizes the history available through one healthcare provider connection (more connections can be later added) so a student can see what is documented, what to ask a provider about missing or completed doses, and have a single place to organize and document their completed past imminizations.

The [starter app](https://github.com/samoanGuy7/Smart-App) supplied SMART sign-in, the general summary and SMART Health Link sharing. My changes put vaccinations first, group related products, keep older doses visible and show the most recent dated entries first. I added readable dates, age at administration, source details when available, dose indicators, exception labels and a vaccination-only copy preview. I also added immunization pagination and separate messages for unavailable and empty results. The broader summary remains expandable.

## Requirement 2 — FHIR data retrieval and use

In [index.html](index.html#L146-L199), `loadSummary(client)` gets the selected patient ID from `client.patient.id`. It starts a direct Patient read and five searches in parallel. In these examples, `{id}` means the ID from the authorized session.

| Request relative to the FHIR base | What the app displays |
| --- | --- |
| `GET Patient/{id}` | Name, gender, birth date and age. Birth date also supports age at vaccination. |
| `GET Immunization?patient={id}&_count=20` | Vaccine product, date, status and available administration details. |
| `GET Condition?patient={id}&_count=20` | Problems from condition codes. |
| `GET AllergyIntolerance?patient={id}&_count=20` | Recorded allergies and intolerances. |
| `GET MedicationRequest?patient={id}&_count=20` | Medication names from orders. An order alone cannot establish current use. |
| `GET Observation?patient={id}&_count=20` | Results, with quantities and units or text when available. |

The read returns one Patient. Each search returns a FHIR search Bundle. The app collects matching resources from `entry[].resource`. The patient filter ties the searches to the same person through references such as `Immunization.patient` and `Observation.subject`. The app follows same-server next links for immunizations. Other sections use the first page only, requesting up to 20 matches per section.

## Requirement 3 — SMART workflow and settings

[launch.html](launch.html#L24-L46) uses [fhirclient 3.0.1](https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js) in the browser. The patient starts outside an EHR. The first value in `launchOptions` (`3`) selects patient standalone mode in this simulator. The sandbox supplies patient context during authorization.

| Setting | Value and purpose |
| --- | --- |
| FHIR base (`iss`) | `sandboxIss` combines the SMART R4 simulator URL, encoded launch options and `/fhir`. The library discovers the authorization and token endpoints from [this server’s SMART configuration](https://launch.smarthealthit.org/v/r4/sim/WzMsIiIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir/.well-known/smart-configuration). |
| Public client ID | `my_web_app` identifies this app to the sandbox. It grants no access by itself. The browser app embeds no client secret. |
| Redirect URI | `index.html` resolves to `https://japulaski97.github.io/smart-fhir-app/index.html`. An authorization server with registered clients checks the return URL against the client’s allowed callbacks so the code goes to the intended app. |
| Context and identity | `launch/patient` requests the selected patient context. `openid` requests OpenID Connect identity and `fhirUser` requests a FHIR reference for the signed-in user. The app uses the patient context for its searches. |
| Read permissions | `patient/Patient.read` and `patient/Immunization.read` support the main view. `patient/Condition.read`, `patient/AllergyIntolerance.read`, `patient/MedicationRequest.read` and `patient/Observation.read` support the other sections in the table above. The token response lists the granted scopes, which may be fewer than requested. For example, if Observation read access is not granted, the results request may be denied. |

1. `FHIR.oauth2.authorize()` starts the redirect to the authorization server. For PKCE, the library keeps a random verifier in the browser and sends its S256 challenge with the request, along with the client ID, requested scopes, redirect URI, audience and state.
2. After approval, the server returns the browser to [index.html](index.html#L108-L117) with a short-lived code and state. The app’s `params` check helps decide when to show a sign-in error. The library uses state to find the saved launch.
3. On a fresh callback, `FHIR.oauth2.ready()` handles exchanging the code and original verifier at the token endpoint. The server checks the verifier against the challenge before issuing an access token. The response also supplies the patient context.
4. The library passes the authorized client to `loadSummary`. The library sends the access token as a bearer token for `client.patient.read()` and `client.request()`. The authorization code is used only for the exchange.

## Requirement 4 — Accurate presentation and missing information

- The vaccine tables group familiar product labels while retaining the source description. They use the calendar date in `occurrenceDateTime`, fall back to `occurrenceString` and show **Date unavailable** when neither exists. Age at dose requires full dates.
- Filled dots count entries marked `completed`. **Not given** entries are labeled and excluded from the count. A subpotent flag is displayed when present. Entries marked `entered-in-error` are excluded from the vaccination tables and copy text.
- [Series logic](index.html#L500-L554) shows a total only when the completed entries agree on a named protocol and authority with usable dose numbers and a total. Graphics are limited to 12 dots. An open dot means that position has no entry here. **Series total unavailable** means the app cannot establish the total. Counts do not determine clinical validity, future doses or school eligibility.
- **No vaccination records found in this source** means no displayable records were found. **Could not load vaccination history** signals a retrieval problem. **None recorded** in a summary section means the query returned no entries. It cannot rule out an allergy or other condition. A failed section search disables full-summary sharing.

## Requirement 5 — Responsible development

Use only synthetic sandbox data. FHIR access is read-only. The SMART library manages session credentials in the browser. They are excluded from the copy preview and IPS document. Sign-out clears this tab’s session storage. Keep passwords, callback codes, tokens, generated links, QR codes and encryption keys out of commits, screenshots and recordings. The public client ID can be shown.

The app reads one source. Providers may hold additional records. Grouping uses product names and may miss unfamiliar wording. The personal copy is for reference. Schools may require separate, signed documentation. This teaching app does not forecast doses or certify series completion.

## Requirement 6 — Kill the Clipboard

**Copy vaccination history** lets a student review and copy the exact text shown, including vaccine names, dates and exception labels. It omits the patient header and other summary sections. If automatic copying fails, select and copy the preview manually. This avoids retyping dates and does not upload a file.

**Full patient summary → Create health link** shares a much broader record. Use only a synthetic patient. Open the generated link in a separate tab or scan the QR code to see what a recipient can read. Look for the same patient and immunizations alongside problems, allergies, medications and results. The recipient can review existing information instead of collecting it again.

[The browser](index.html#L250-L339) builds an International Patient Summary (IPS) document Bundle from the fetched resources, starting with a Composition. This uses the retrieved data, including original immunization resources, independently of the filtered copy preview. The browser encrypts the document locally with a fresh key and uploads the encrypted file to the [public demo service](https://api.vaxx.link) using a separate management token. The SMART Health Link contains the manifest URL and decryption key. The [recipient viewer](https://viewer.tcpdev.org/) retrieves and decrypts the file. Anyone with the full link or QR code may read it. Signing out of the app does not revoke it.

This is a demonstration of sharing, without formal IPS validation. A future improvement would let patients select a vaccination-only subset for electronic sharing.

## Hosting and references

GitHub Pages serves the root of `main` with `.nojekyll`. No build step is needed. See [SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html), [International Patient Summary](https://hl7.org/fhir/uv/ips/) and [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html).
