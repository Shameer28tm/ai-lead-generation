# Zcloud Digitech — AI Lead Generation & Enrichment
## n8n setup guide (Tanglish)

Indha guide use panni workflow JSON import pannitu, unga own API keys and Google account connect panni leads-ai Google Sheets CRM-la save pannalaam.

> **Security first:** Workflow JSON public-ah irukkum. API keys, OAuth Client Secret, access tokens, passwords, personal sheet IDs share panna koodadhu. Ovvoru user-um own credentials create pannanum.

## 1. Workflow enna pannum?

1. **Search Settings** — search keyword, country, language, Gemini model configure pannuvanga.
2. **Fetch Google Maps Leads** — Serper Places API moolama business name, address, phone, rating, website data collect pannum.
3. **Split / Deduplicate / Normalize** — ovvoru business-ai separate item-ah process panni duplicate remove pannum.
4. **Website Available? / Scrape Public Website** — website irundha public page content fetch panna try pannum.
5. **Extract Website Data** — available page text-la email candidates extract pannum. Website illa-na fallback route use pannum.
6. **Prepare Gemini Enrichment / Generate Gemini Enrichment** — public evidence base panni business summary, services, automation ideas, outreach subject/body generate pannum.
7. **Parse AI Enrichment** — Gemini JSON response-ai fields-ah convert pannum.
8. **Google Sheets - Save Leads** — result-ai CRM sheet-la append pannum.

Generated outreach is a **draft for human review**. Automatic email sending is not part of this workflow.

## 2. Before you start

- Working n8n instance.
- This repository's workflow JSON.
- Serper account and API key.
- Google AI Studio account and Gemini API key.
- Google account for Google Sheets.
- Access to Google Cloud Console.

## 3. Import the workflow JSON

1. n8n-la login pannunga.
2. Workflows page-la new workflow open pannunga.
3. Editor top-right **⋯** menu click pannunga.
4. **Import from File** select pannunga.
5. Download panna `zcloud_ai_lead_generation_public.json` file choose pannunga.
6. Canvas-la nodes and connections load aagudha check panni Save pannunga.
7. Imported workflow credentials automatic-ah connect aagathu. Neenga own keys and OAuth credential add pannanum.

## 4. Serper API key create & connect

1. [serper.dev](https://serper.dev/) open panni sign up / login pannunga.
2. Dashboard-la API key copy pannunga.
3. n8n workflow-la **Fetch Google Maps Leads** node open pannunga.
4. Header `X-API-KEY` value-la unga key paste pannunga.
5. Header `Content-Type` = `application/json` irukkanum.
6. Node Execute Step panni Places results varudha verify pannunga.

Use your own key only. Public JSON-la `YOUR_SERPER_API_KEY` placeholder irukkum.

## 5. Gemini API key create & connect

1. [Google AI Studio API Keys](https://aistudio.google.com/apikey) open pannunga.
2. Google account-la sign in pannunga.
3. **Create API key** click panni correct project select pannunga.
4. Key copy pannunga; chat, README, public workflow-la paste panna vendam.
5. n8n-la **Generate Gemini Enrichment** node open pannunga.
6. Header `x-goog-api-key` value-la unga Gemini API key paste pannunga.
7. `Content-Type` = `application/json`; method = `POST` nu verify pannunga.

Workflow URL model setting-ai dynamic-ah read pannum:

```text
https://generativelanguage.googleapis.com/v1beta/models/{{$('Search Settings').first().json.gemini_model}}:generateContent
```

### Gemini model select panradhu

1. **Search Settings** node open pannunga.
2. `gemini_model` field-la unga AI Studio project-ku available exact model ID enter pannunga.
3. Guess panna vendam; [Gemini models documentation](https://ai.google.dev/gemini-api/docs/models) and AI Studio-la available list check pannunga.
4. Model ID update pannina URL expression change panna thevai illa.

## 6. Google Sheets CRM create panradhu

1. [Google Sheets](https://sheets.google.com) open panni Blank spreadsheet create pannunga.
2. Spreadsheet name: **Zcloud AI Lead CRM**.
3. Bottom-la tab `Sheet1` irundha right-click → Rename → **Leads**.
4. Row 1-la indha headers-ai exact-ah create pannunga:

```text
Business Name | Category | Address | Phone | Website | Google Rating | Review Count | CID | Scrape Status | Extracted Email | AI Summary | Services Observed | Booking Method | Automation Opportunities | AI Confidence | Draft Subject | Draft Body | Email Status | Evidence Notes | Source | Search Query | Enriched At
```

5. Header names exact-ah match aaganum. Workflow-la Google Sheets node mapping already defined; unga tab header spelling same-ah irukkanum.

## 7. Google Cloud OAuth setup (self-hosted n8n)

Google Sheets OAuth connect panna Google Cloud project, Sheets API, Drive API, OAuth Client ID/Secret thevai.

1. [Google Cloud Console](https://console.cloud.google.com/) open pannunga.
2. Project selector → **New Project** → example name `Zcloud n8n Sheets` → Create.
3. **APIs & Services → Library** open pannunga.
4. **Google Sheets API** search panni Enable pannunga.
5. **Google Drive API** search panni Enable pannunga.
6. **Google Auth Platform** open panni consent / branding setup start pannunga.
7. App name and support/contact email fill pannunga.
8. Audience-la personal Gmail users-ku usually **External** select pannunga.
9. App Testing mode-la irundha **Audience → Test users**-la n8n connect panna pora exact Gmail add pannunga.

### OAuth Client ID create panradhu

1. Google Cloud → **Clients** (or **APIs & Services → Credentials**) open pannunga.
2. **Create Client → OAuth client ID** choose pannunga.
3. Application type = **Web application**.
4. Name = `n8n Google Sheets OAuth`.
5. n8n tab-ku thirumbi **Credentials → New credential → Google Sheets OAuth2 API** open pannunga.
6. n8n credential panel-la display aagura **OAuth Redirect URL** copy pannunga.
7. Google Cloud OAuth client-la **Authorized redirect URIs** section-la andha exact URL paste pannunga. Example mattum use panna vendam.
8. Create click panni Client ID and Client Secret copy pannunga.

Example format only:

```text
https://YOUR-N8N-DOMAIN/rest/oauth2-credential/callback
```

**Important:** Each n8n instance-ku redirect URL different aagalaam. Credential screen-la kaattura exact URL dhaan use pannanum.

## 8. n8n-la Google Sheets connect panradhu

1. n8n → **Credentials → New credential → Google Sheets OAuth2 API**.
2. Google Cloud-la create panna Client ID and Client Secret paste pannunga.
3. Save / **Sign in with Google** click pannunga.
4. Correct Google account select panni permissions Allow pannunga.
5. Credential connected nu confirm pannunga.
6. **Google Sheets - Save Leads** node open pannunga.
7. Newly connected credential select pannunga.
8. Resource = **Sheet Within Document**; Operation = **Append Row**.
9. Document dropdown-la **Zcloud AI Lead CRM** select pannunga.
10. Sheet dropdown-la **Leads** select pannunga.

OAuth app Testing mode-la irundha refresh token expiry / reconnect thevai varalaam. Long-term deployment-ku Google OAuth publishing and verification requirements review pannunga.

## 9. Field mapping reference

Current workflow mapping:

| Google Sheet field | Workflow field |
|---|---|
| Business Name | `businessName` |
| Website | `website` |
| Extracted Email | `primaryEmail` |
| Phone | `phone` |
| AI Summary | `aiSummary` |
| Draft Subject | `draftSubject` |
| Draft Body / Generated Pitch | `draftBody` |
| Scrape Status | `scrapeStatus` |
| Evidence Notes | `evidenceNotes` |

Gemini output parser-la `outreach_body` → `draftBody` mapping irukku. `draftBody` blank-ah irundha **Generate Gemini Enrichment** raw output and **Parse AI Enrichment** node output inspect pannunga.

## 10. One-lead test run

1. Search Settings-la small query set pannunga; example `Dentists in Chennai`.
2. Serper node Execute Step panni business records varudha paarunga.
3. Split Out / Deduplicate / Normalize nodes-la data correct-ah pass aagudha check pannunga.
4. Website Scrape node-la URL field `website` use aagudha check pannunga.
5. Website block / no website irundhaal workflow fallback route use pannum; blocked website-ai bypass panna try panna vendam.
6. Gemini node execute panni response-la `candidates → content → parts → text` varudha inspect pannunga.
7. Parse AI Enrichment output-la `draftBody` and `draftSubject` populated-ah irukka check pannunga.
8. Google Sheets node execute panni one row append aagudha verify pannunga.
9. One-lead test pass aana apram dhaan bigger batch run pannunga.

## 11. Common errors & fixes

| Error | Meaning | Fix |
|---|---|---|
| `400 API_KEY_INVALID` | Gemini key invalid / wrong key | AI Studio-la valid key create panni header update pannunga. |
| `429 TooManyRequests` | RPM / daily quota / rate limit exceed | AI Studio Rate Limit check; batch sequential-ah process; wait/retry or suitable available model use. |
| `503 ServiceUnavailable` | Temporary Gemini service problem | Exponential backoff retry. |
| Generated Pitch blank | `draftBody` reach aagala or parse failed | Raw Gemini response and parser output check; `outreach_body` → `draftBody` mapping verify. |
| Sheet with name Leads not found | Tab name mismatch | Google Sheet bottom tab exact-ah `Leads` rename/select. |
| 404 Requested entity not found | Wrong spreadsheet ID or sheet reference | Correct Document dropdown/ID and tab reselect. |
| 403 access_denied | OAuth test user / permissions issue | Exact Gmail address Test users-la add panni reconnect. |
| redirect_uri_mismatch | Redirect URL mismatch | n8n credential-la kaattura exact URL Google Cloud-la paste. |
| Website 403 / 406 | Site/WAF automation request block | Respect the block; continue with Maps data / permitted sources. |

## 12. Security & responsible use

- API keys and OAuth Client Secret-ai JSON-la hardcode panna vendam. Placeholders replace pannumbodhu public repository-la commit panna koodadhu.
- Keys-ai n8n credential fields-la configure pannunga; workflow share panna munnadi secrets inspect pannunga.
- Google Sheet access limited users-kku mattum share pannunga.
- Public business data-ai responsible-ah use pannunga.
- Outreach draft-ai human review pannunga; contact details verify pannunga; opt-out requests respect pannunga.
- Website access control / WAF-ai bypass panna try panna vendam.

## 13. Go-live checklist

- [ ] Workflow JSON imported and saved.
- [ ] Serper API key configured and test passed.
- [ ] Gemini API key configured and one prompt test passed.
- [ ] Gemini model ID confirmed available in AI Studio.
- [ ] Google Sheets API and Google Drive API enabled.
- [ ] OAuth redirect URI exact match.
- [ ] Test user configured (if OAuth app is in Testing).
- [ ] Google Sheets OAuth credential connected.
- [ ] Spreadsheet exists and tab is named exactly `Leads`.
- [ ] One test row successfully appended.
- [ ] Generated Pitch / Draft Body populated and reviewed.
- [ ] No secrets or private data in the public JSON.

## Official links

- n8n workflow import/export: https://docs.n8n.io/workflows/export-import/
- n8n Google OAuth: https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/
- Google AI Studio API keys: https://aistudio.google.com/apikey
- Gemini models: https://ai.google.dev/gemini-api/docs/models
- Gemini rate limits: https://ai.google.dev/gemini-api/docs/rate-limits
- Gemini generateContent API: https://ai.google.dev/api/generate-content
- Google Cloud Console: https://console.cloud.google.com/
- Google Sheets: https://sheets.google.com/
- Serper: https://serper.dev/

---

**ZCLOUD DIGITECH — Build. Automate. Scale.**
