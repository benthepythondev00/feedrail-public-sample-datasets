# FeedRail US FMCSA New Carrier Authority Sample (December 2026)

A free 50-row snapshot of newly authorized US motor carriers from FeedRail's daily FMCSA freight feed. It shows the exact fields, values and row shape a FeedRail freight subscription delivers, so a data team can test parsing, filters and scoring before buying anything.

Snapshot date: 2026-12-19. The live FeedRail feed held 7,406 US FMCSA carriers on that date (https://getfeedrail.com/api/metrics). These 50 rows span 24 states and authority dates 2026-12-15 to 2026-12-16.

![FeedRail website](assets/getfeedrail-home.png)

## Files

| File | Rows | What it is |
| --- | --- | --- |
| `data/fmcsa-new-authorities-2026-12-19.csv` | 50 | The snapshot as a UTF-8 CSV with 13 columns. |
| `data/fmcsa-new-authorities-2026-12-19.json` | 50 | The same 50 records as a JSON array of objects. |
| `data/fmcsa-field-dictionary.csv` | 13 | Field name, type and description for every column. |
| `datapackage.json` | - | Frictionless Data Package descriptor with license, sources, field schemas and resource paths. |

## Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `dot_number` | string | USDOT number, kept as text to preserve leading zeros. |
| `legal_name` | string | Legal business name registered with FMCSA. |
| `dba_name` | string | Doing-business-as name when registered, empty otherwise. |
| `phy_city` | string | Physical business city. |
| `phy_state` | string | Two-letter US state code. |
| `phy_zip` | string | ZIP code of the physical business address. |
| `power_units` | integer | Trucks reported in the FMCSA census. |
| `total_drivers` | integer | Drivers reported in the FMCSA census. |
| `fleet_tier` | string | FeedRail fleet segment, `owner_operator` or `small_fleet` in this sample. |
| `operation_class` | string | FMCSA operating class, such as `AUTHORIZED FOR HIRE` or `PRIVATE PROPERTY`. |
| `cargo_json` | string | JSON array of registered cargo classes. |
| `add_date` | date | Date the authority was added in the FMCSA feed. |
| `is_new_authority` | integer | `1` when the record is a new authority in this snapshot. |

The raw FeedRail freight feed also carries `phone`, `email_address` and `company_officer` from the FMCSA record. Those three contact fields are removed from this public snapshot. The paid feed keeps all 16 fields when FMCSA publishes them.

## What the data is

Every row is a business entity registration from the FMCSA Company Census File published by the US Department of Transportation. FeedRail filters the public federal records to newly added authorities, normalizes field names and adds a fleet tier. Values are reported by carriers on their FMCSA registration and can change when a carrier updates its record. Verify important records against FMCSA before making a contract or safety decision.

Source dataset: https://datahub.transportation.gov/Trucking-and-Motorcoaches/Company-Census-File/az4n-8mr2

FeedRail is an independent service and is not affiliated with FMCSA or the US Department of Transportation.

## License

The underlying FMCSA records are US federal government public data. The packaged snapshot, schema and field dictionary are dedicated to the public domain under CC0 1.0 Universal: https://creativecommons.org/publicdomain/zero/1.0/

Attribution is not required. Linking to https://getfeedrail.com is welcome when you reuse the snapshot.

## Live sample and production feed

The same columns are available from the keyless FeedRail sample endpoint:

```bash
curl "https://getfeedrail.com/api/samples/freight?limit=50"
curl "https://getfeedrail.com/api/samples/freight?format=csv&state=TX&limit=25"
```

The live endpoint returns up to 50 rows per request with filters for `state`, `segment` (`insurance` or `factoring`) and `limit`. Production feeds deliver daily or weekly updates by API, webhook, S3, warehouse sync or CSV. FeedRail also publishes keyless samples for PropTech rental and sale listings (`https://getfeedrail.com/api/samples/proptech`) and DACH price monitoring (`https://getfeedrail.com/api/samples/dach`).

Plans start at $750/mo for the US freight feed, $990/mo for PropTech and EUR 990/mo for DACH. Annual prepay costs 10 monthly payments (2 months free). Current plans are published at https://getfeedrail.com/api/plans and a side-by-side comparison with Bright Data, CarrierOk, Daily DOT Data, BatchData and HelloData is at https://getfeedrail.com/compare.

## FAQ

**Is this FMCSA sample free to use?**
Yes. The 50-row snapshot is CC0 1.0 public domain and the source records are US federal public data.

**How many rows are in this snapshot?**
50 rows with 13 fields each. The live FeedRail freight feed held 7,406 carrier records on 2026-12-19.

**How do I get daily updates for all 7,406 carriers?**
FeedRail sells the full daily feed from $750/mo with self-serve checkout, or $7,500/yr (2 months free). A custom 50-row proof on your own filters is available within 24 hours at https://getfeedrail.com/#spec.

**Does this snapshot include carrier phone numbers or email addresses?**
No. This public snapshot removes `phone`, `email_address` and `company_officer`; the production feed includes them when FMCSA publishes them.

**How is a FeedRail feed delivered?**
By REST API, webhook, S3 bucket, warehouse sync or scheduled CSV, on a daily or weekly cadence. The API, webhook and CSV outputs use the same field names as this snapshot.
