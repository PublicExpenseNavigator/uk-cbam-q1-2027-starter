# UK CBAM starter for 1 January 2027

Plain-English starter files for UK importers who need to understand **UK CBAM** (the UK Carbon Border Adjustment Mechanism).

**Publisher:** Harmony UK Apps  
**Contact:** [hello@harmonycompliance.co.uk](mailto:hello@harmonycompliance.co.uk)

> Reference starter templates only — not regulated legal, customs, or tax advice.

This repository is a **sample pack**. It does **not** contain the CBAM Vault calculation engine.

## What UK CBAM is, in everyday words

From **1 January 2027**, the UK applies CBAM to certain imported goods whose production is linked to carbon emissions. The five sectors are:

- Aluminium
- Cement
- Fertiliser
- Hydrogen
- Iron and steel

Official list of goods in scope: [Check which goods are in scope of CBAM](https://www.gov.uk/government/publications/check-which-goods-are-in-scope-of-carbon-border-adjustment-mechanism-cbam)

## The £50,000 registration threshold

You may need to **register** for CBAM when either of these is true, on or after 1 January 2027:

1. You expect to import CBAM goods worth **£50,000 or more in the next 30 days**.
2. On the first day of a month, you check the previous 12 months and find you have imported CBAM goods worth **£50,000 or more**.

Do not count CBAM goods imported before 1 January 2027.

Official guide: [Work out the date you’ll need to register for CBAM](https://www.gov.uk/guidance/work-out-the-date-youll-need-to-register-for-carbon-border-adjustment-mechanism-cbam)

## Under £50,000, records can still matter

Registration and record-keeping are not the same thing.

GOV.UK says **anyone importing CBAM goods into the UK** needs to keep records of those goods from **1 January 2027**. That includes importers whose imports stay under £50,000, and importers who rely on an exemption. Keep evidence that shows why goods did not count, if you rely on an exemption.

HMRC says records must be kept for **6 years**. A fixed penalty of **£500** may apply if CBAM records are not kept.

Records should cover, for each CBAM good:

- the 8-digit commodity code and description
- the tax point date (when it first entered the UK or cleared customs)
- the value
- the weight, as net mass in kilograms, excluding packaging
- proof of origin
- evidence for any exemption from CBAM

Official guide: [Keeping records for CBAM](https://www.gov.uk/guidance/keeping-records-for-carbon-border-adjustment-mechanism-cbam)

## What’s in this repo

| File | What it is |
| --- | --- |
| `README.md` | This plain-English guide |
| `sample-imports.csv` | A fictional UK importer spreadsheet in the same columns CBAM Vault expects |
| `mcp-config.example.json` | Ready-to-paste settings so Claude Desktop or Cursor can talk to the free CBAM Vault checker |
| `LICENSE` | MIT licence |

## Sample CSV columns

Required columns:

- `commodity_code`
- `tax_point_date` (YYYY-MM-DD)
- `value_gbp`

Optional columns:

- `declaration_ref`
- `description`
- `net_mass_kg`
- `origin_country` (2-letter country code)
- `exemption_reason`
- `exemption_evidence`

The rows in `sample-imports.csv` are **fictional examples**. They are the same sample layout used by the CBAM Vault “Load Sample UK Importer CSV” button. Replace them with your own import records before you rely on any result.

## Try it in one click

1. Open [CBAM Vault](https://cbam-vault.pen-160.workers.dev/).
2. Click **Load Sample UK Importer CSV**, or upload `sample-imports.csv` from this repo.
3. Run the £50,000 threshold and 6-year record check.

The checker runs in your browser. Your spreadsheet is not uploaded to our servers.

## Connect an AI assistant (optional)

MCP is a standard way for an AI assistant, such as Claude Desktop or Cursor, to call a tool.

Free MCP endpoint:

`https://cbam-vault.pen-160.workers.dev/mcp`

Copy the matching block from [`mcp-config.example.json`](mcp-config.example.json).

- **Cursor:** put the `cursor` block into `.cursor/mcp.json`.
- **Claude Desktop:** put the `claude_desktop` block into `claude_desktop_config.json`. Claude Desktop uses a small local helper called `mcp-remote`, started with `npx`.

More install notes: [CBAM Vault install page](https://cbam-vault.pen-160.workers.dev/install)

## Licence and notice

MIT License. See [LICENSE](LICENSE).

Reference starter templates only — not regulated legal, customs, or tax advice.

GOV.UK content is available under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
