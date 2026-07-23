# holiday-data

Observed public holidays for the national and subdivision calendars that
[tilwhen](https://tilwhen.com) sources from official primary references, with
correct weekend-substitution logic: the **observed** day off as well as the
**legal** date.

This is **not** a worldwide dataset. Coverage is only what we can verify against
an official government source. Corrections and well-sourced additions are welcome.

## Coverage

| Code | Calendar | Official source |
|---|---|---|
| `US` | United States (federal) | U.S. Office of Personnel Management |
| `GB` | United Kingdom (England & Wales) | GOV.UK |
| `GB-SCT` | United Kingdom (Scotland) | GOV.UK |
| `GB-NIR` | United Kingdom (Northern Ireland) | GOV.UK |
| `CA` | Canada | Government of Canada |
| `AU` | Australia (national) | Fair Work Ombudsman |
| `UG` | Uganda | Public Holidays Act, Cap 174 |

Years covered: **2024-2035**. Dataset version: **2026.07.1**.

## Why another holiday dataset

Most lists give you the legal date and stop there. Deadlines run on the
**observed** day off, which is often a different date. This dataset records both
and applies each jurisdiction's real substitution rule:

- **US**: a holiday on Saturday is observed the preceding Friday; on Sunday, the
  following Monday.
- **UK, Canada, Australia**: a holiday on a weekend rolls forward to the next
  free weekday. Back-to-back cases (Christmas Day and Boxing Day on a weekend)
  are resolved so two holidays never claim the same day.
- **Uganda**: Ugandan law has no weekend-substitution rule, so the observed date
  always equals the legal date.

Holidays whose dates are officially **declared** each year (for example
moon-sighting Eid) are included only for years with an official declaration.
Missing years are omitted, never estimated, and are listed under `coverageGaps`.

## Format

Everything is in [`holidays.json`](holidays.json):

```jsonc
{
  "version": "2026.07.1",
  "yearRange": [2024, 2035],
  "sources": {
    "opm": { "title": "Federal Holidays", "url": "https://www.opm.gov/...", "publisher": "U.S. Office of Personnel Management", "retrievedAt": "2026-07-12" }
  },
  "jurisdictions": [
    {
      "code": "US",
      "label": "United States",
      "sourceIds": ["opm"],
      "observanceRule": "US federal rule: a holiday on Saturday is observed ...",
      "coverageGaps": [],
      "holidays": [
        {
          "year": 2026,
          "name": "Independence Day",
          "date": "2026-07-03",     // observed day off (after substitution)
          "nominal": "2026-07-04",  // legal date, before substitution
          "moved": true,            // date != nominal
          "status": "rule"          // "rule" (statutory) | "declared" (per-year)
        }
      ]
    }
  ]
}
```

Field notes:

- `date` is the observed day off; `nominal` is the legal date; `moved` is `true`
  when they differ.
- `status` is `rule` when the date comes from a statutory recurring rule, or
  `declared` when it is an official per-year date.
- `coverageGaps` lists `declared` holidays with no official date for a year in
  range, so you can see exactly what is missing rather than trusting a guess.

## Sources

- **US**: [Federal Holidays](https://www.opm.gov/policy-data-oversight/pay-leave/federal-holidays/), U.S. Office of Personnel Management
- **UK (all three calendars)**: [UK bank holidays](https://www.gov.uk/bank-holidays), GOV.UK
- **Canada**: [Public holidays](https://www.canada.ca/en/revenue-agency/services/tax/public-holidays.html), Government of Canada
- **Australia**: [Public holidays](https://www.fairwork.gov.au/employment-conditions/public-holidays), Fair Work Ombudsman
- **Uganda**: [Public Holidays Act, Cap 174](https://ulii.org/akn/ug/act/1965/23), ULII / Laws.Africa; Eid dates per Uganda Muslim Supreme Council moon sighting and Ministry of Public Service declarations

## How it is generated

`holidays.json` is generated from tilwhen's holiday engine, the same code that
powers the site's deadline calculators, so the data here matches what the site
computes. It is regenerated when the dataset version changes.

## License

Licensed under [CC BY 4.0](LICENSE). Use it freely, including commercially;
please attribute **tilwhen (https://tilwhen.com)**. See [`LICENSE`](LICENSE).
