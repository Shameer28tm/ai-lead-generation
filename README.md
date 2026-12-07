# Zcloud Digitech — AI Lead Generation

An n8n workflow that discovers public business listings, attempts to enrich available business details with Gemini, and appends reviewed results to Google Sheets.

## Downloads

- **[Download the n8n workflow JSON](./zcloud_ai_lead_generation_public.json)**
- **[Read the step-by-step setup guide](./SETUP_GUIDE.md)**

## Stack

- n8n (tested workflow structure on n8n 2.49.9; review node compatibility on other versions)
- Serper Places API
- Google Gemini API
- Google Sheets OAuth2

## Quick start

1. Download the workflow JSON and import it into your n8n instance.
2. In **Search Settings**, set the search query, country code, language code, and a Gemini model ID available to your AI Studio project.
3. Add your own Serper API key in **Fetch Google Maps Leads**.
4. Add your own Gemini API key in **Generate Gemini Enrichment**.
5. Create a Google Sheet with a tab named **Leads**, then connect your own Google Sheets OAuth2 credential.
6. Test with one or two results before running a larger batch.

See [SETUP_GUIDE.md](./SETUP_GUIDE.md) for the full instructions, OAuth configuration, field mapping, and troubleshooting.

## Security

- The public workflow file contains placeholders, not working API keys.
- Never commit API keys, OAuth client secrets, access tokens, passwords, or private spreadsheet data.
- Create your own credentials in n8n after importing the workflow.
- Review generated outreach drafts manually. This workflow is intended for human review, not automatic email sending.
- Respect website access controls; some websites may block automated requests.

## License

No license has been added yet. Unless a license is added, standard copyright applies; do not assume the workflow is open-source licensed.
