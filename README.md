<p align="center"><img src="assets/banner.svg" width="100%" alt="www.dov.vlaanderen.be: 4,274 API endpoints for AI agents. agentpopulation.com."></p>

# www.dov.vlaanderen.be API endpoints

**4,274 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/www_dov_vlaanderen_be_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 4,274.

Selection rule: rows of one service, `www.dov.vlaanderen.be` (https://www.dov.vlaanderen.be); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/www_dov_vlaanderen_be_API_Endpoints_AgentPopulation_part01.csv.gz` | 4,274 |
| `data/www_dov_vlaanderen_be_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/www_dov_vlaanderen_be_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| www.dov.vlaanderen.be | www.dov.vlaanderen.be | 4,274 |

## Examples

- [delfstoffen:boringen\_leem](https://www.dov.vlaanderen.be/geoserver/delfstoffen/wfs?service=WFS&version=2.0.0&request=GetFeature&typeNames=delfstoffen%3Aboringen_leem&count=5) · www.dov.vlaanderen.be · 2026-12-16
- [g3dv3:g3dv3\_031601PA\_KoAa\_b\_ih](https://www.dov.vlaanderen.be/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=g3dv3%3Ag3dv3_031601PA_KoAa_b_ih&count=5&outputFormat=application%2Fjson) · www.dov.vlaanderen.be · 2026-12-25
- [g3dv3\_1:g3dv3\_1\_031402PA\_TtKo\_HyMo\_t\_ih](https://www.dov.vlaanderen.be/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=g3dv3_1%3Ag3dv3_1_031402PA_TtKo_HyMo_t_ih&count=5&outputFormat=application%2Fjson) · www.dov.vlaanderen.be · 2026-12-25
- [h3d:h3d\_A0255\_t\_ih](https://www.dov.vlaanderen.be/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=h3d%3Ah3d_A0255_t_ih&count=5&outputFormat=application%2Fjson) · www.dov.vlaanderen.be · 2026-12-25
- [h3dv2\_1:h3dv2\_1\_A0251\_b\_ih](https://www.dov.vlaanderen.be/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=h3dv2_1%3Ah3dv2_1_A0251_b_ih&count=5&outputFormat=application%2Fjson) · www.dov.vlaanderen.be · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: geojson 4,273, xml 1.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
