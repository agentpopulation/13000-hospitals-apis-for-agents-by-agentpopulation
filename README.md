<p align="center"><img src="assets/banner.svg" width="100%" alt="Hospitals and clinics: 13,442 API endpoints for AI agents. agentpopulation.com."></p>

# Hospitals and clinics API endpoints

**13,442 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,033 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Hospitals_and_clinics_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 13,442.

Selection rule: rows whose title contains one of these words: `hospital, hospitals, clinic, clinics`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Hospitals_and_clinics_API_Endpoints_AgentPopulation_part01.csv.gz` | 13,442 |
| `data/Hospitals_and_clinics_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Hospitals_and_clinics_API_Services_AgentPopulation.csv` | 2,033 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization bB9Y1bGKerz1PTl5 | services2.arcgis.com | 547 |
| ArcGIS organization avPnMsVZCi41V9RF | services2.arcgis.com | 276 |
| data.cms.gov | data.cms.gov | 258 |
| ArcGIS organization HmwnYiJTBZ4UkySc | services1.arcgis.com | 235 |
| ArcGIS organization YvRE5Q6gps7Dp1rh | services6.arcgis.com | 219 |
| ArcGIS organization 6EuFgO4fLTqfNOhu | services9.arcgis.com | 205 |
| ArcGIS organization OO2s4OoyCZkYJ6oE | services6.arcgis.com | 205 |
| ArcGIS organization 0MSEUqKaxRlEPj5g | services1.arcgis.com | 205 |
| data.oregon.gov | data.oregon.gov | 185 |
| Geospatial Analysis Lab (GsAL) at USF (ArcGIS Online) | services5.arcgis.com | 173 |

## Examples

- [Health & Hospitals System - Outpatient Registrations, by ZIP - Fiscal Year 2011](https://datacatalog.cookcountyil.gov/resource/3ghu-xq7n.json?$limit=5) · datacatalog.cookcountyil.gov · 2026-12-16
- [MedExpress Clinics](https://services7.arcgis.com/m3xsc5NWQ8QfsVYt/arcgis/rest/services/Health_Care_Clinics_Thomas_McClung_WFL1/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization m3xsc5NWQ8QfsVYt · 2026-12-17
- [MedExpress Clinics](https://services1.arcgis.com/AXaYBvnJsB5Q7sDF/arcgis/rest/services/Health_Care_Clinics_Rebeca_Garcia_WFL1/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Cal State LA (ArcGIS Online) · 2026-12-18
- [Region 1 MRSE Hospital MCI Drill results](https://services6.arcgis.com/ritCBtUKIwVmwnta/arcgis/rest/services/survey123_85d72_results/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization ritCBtUKIwVmwnta · 2026-12-20
- [Healthcare\_Facilities\_NEW/Hospitals / M\_CO.Hospitals](https://maps.co.monterey.ca.us/server/rest/services/Healthcare_Facilities_NEW/Hospitals/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.co.monterey.ca.us · 2026-12-24

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 12,892, csv 206, xml 203, geojson 141.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
