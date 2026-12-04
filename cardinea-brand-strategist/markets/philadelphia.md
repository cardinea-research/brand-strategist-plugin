# Philadelphia: geography and live source directory

*No dated empirical figures are current defaults here; open the original sources before using their facts.*

Industry-neutral: access, jurisdiction and local evidence; the industry file supplies mechanism and metric definitions.

## At a glance
- Covers: Philadelphia and selected southeastern Pennsylvania and South Jersey corridors; treat Wilmington/Delaware and more distant corridors separately.
- Read first: "1. Geography", "5. Access, workers and visitors", and applicable entries in "6. Local rules by domain".
- Limits: selective operating context; no complete DMA, county census, site study or competitor roster; no licensed county or ZIP map.
- Sources read: selected official sources, November 19, 2026; reopen the source for current coverage.
- Pointer only; it never replaces the sections it names.

## 1. Geography
Keep separate: Philadelphia city/county, DVRPC's nine-county Pennsylvania/New Jersey planning region, the Philadelphia–Camden–Wilmington PA–NJ–DE–MD MSA used in BLS May 2025 OEWS, and the television DMA. Wilmington's place in the MSA name does not put it in the DVRPC footprint. Verify the Census/OMB definitions and series before combining counts. Sources: https://frontend.dvrpc.org/workprogram/ ; https://www.bls.gov/oes/2025/may/msa_def.htm ; https://www.census.gov/programs-surveys/metro-micro/about/delineation-files.html .
A county match routes this file only. For TV, confirm the current authorized vendor boundaries; a separately labeled MSA or county proxy per `core/regional-lens.md` is not a DMA estimate, and a platform's delivery footprint may differ again. Source: https://www.nielsen.com/dma-regions/ .
Verify state, municipality and parcel/service address before assigning jurisdiction. Delaware County, PA is not Delaware the state; Camden and Montgomery are ambiguous without a state; “Greater Philadelphia” names no single dataset footprint.

## 2. People and economy
Compare residents, daytime employees, students, visitors and realistic customers separately. Center City/University City, suburban corridors and South Jersey trips are hypotheses for relevant occasions, not stand-ins for exposed or reachable customers. Match dayparts and category behavior before borrowing an area trend.
ACS: resident/household counts; OnTheMap: job origins; QCEW: covered employment/establishments. An occupied address is not a category customer, and a job count is not unique people or foot traffic. Sources: https://data.census.gov/ ; https://onthemap.ces.census.gov/ ; https://www.bls.gov/cew/ .

## 3. Prices, wages and jurisdiction
BLS local Philadelphia–Camden–Wilmington CPI tracks change in the stated consumer basket, not absolute cross-market prices or operator costs; read the coverage note and never slide silently from the area series to one neighborhood. Route: https://www.bls.gov/regions/subjects/consumer-price-indexes.htm .
Cost with the actual worksite, status, wage and hours. Verify wage rules by state/locality, and the Philadelphia Wage Tax/withholding separately where applicable; it is not a minimum wage or a recruiting-wage benchmark. Sources: https://www.dol.gov/agencies/whd/flsa ; https://www.phila.gov/services/business-self-employment/business-taxes/wage-tax-employers/ .

## 4. Climate and seasons
Winter storms, heat and rain or flooding are candidate capacity/access disruptions, not default sales explanations. Match observed dates, areas, service hours and event controls, using station records or closures for the relevant footprint, not a metro-wide modifier. NOAA station route: https://www.ncei.noaa.gov/access/search/data-search/daily-summaries .

## 5. Access, workers and visitors
- Separate Delaware River crossing trips from Schuylkill corridor, suburban and neighborhood trips. For I-95, I-76, bridge routes and access points, verify actual time, direction, tolls, works, site turns, parking and alternatives. Sources: https://www.511pa.com/ ; https://www.drpa.org/travel/travel-advisories.asp .
- SEPTA and PATCO: check current lines, exact stations and transfers, service day and realistic door-to-door trips. A map is not active service, and a service region is not an operator's reach. Sources: https://www.septa.org/schedules/ ; https://www.ridepatco.org/schedules/schedules.asp .
- Estimate observed or feasible visits/completed jobs against the matched alternative. Bridge traffic, station entries and events alone cannot identify local shoppers, added sales or independence across media or store cells.

## Rule-domain index

A route, not a finding: open a row only when the decision's lever touches it (`core/sources.md`, "Lookup method", step 2), then verify on the official source before stating anything. "Verify live", "not checked", "not built" and "not found" never mean no rule exists. No rates, thresholds or effective dates here.

| Domain | Jurisdiction | Where to look | Status when read | Read |
| --- | --- | --- | --- | --- |
| Menu, nutrition and allergen disclosure | Pennsylvania | `markets/states/pennsylvania.md`, row A | see sheet | — |
| Work scheduling | Pennsylvania | `markets/states/pennsylvania.md`, row B | see sheet | — |
| Work scheduling | Philadelphia | Advance notice of schedules for covered service, retail and hospitality employees: https://www.phila.gov/media/20191218103134/Fair-Workweek-Law.pdf | verify live | November 22, 2026 |
| Auto-renewal, subscriptions and consumer contract cancellation | Pennsylvania | `markets/states/pennsylvania.md`, row C | see sheet | — |
| Bags, packaging and serviceware | Pennsylvania | `markets/states/pennsylvania.md`, row D | see sheet | — |
| Bags, packaging and serviceware | Philadelphia | Carryout and delivery bag restrictions for retail businesses: https://www.phila.gov/programs/plastic-bag-ban/frequently-asked-questions/ | in force | November 22, 2026 |
| Consumer data and privacy; text-message and call consent | Pennsylvania | `markets/states/pennsylvania.md`, row E | see sheet | — |
| Taxes on specific products | Philadelphia | Distribution tax for sweetened beverages: https://www.phila.gov/services/business-self-employment/business-taxes/philadelphia-beverage-tax/ | verify live | November 22, 2026 |
| State limits on local rules | Pennsylvania | `markets/states/pennsylvania.md`, row F | see sheet | — |
| Site and use permits, sales and local taxes, licensed trades, inspections | as section 6 states | Section 6 | see entry | November 19, 2026 |
| Other cities and counties, and any part of the metro in another state, all domains (New Jersey, Delaware, Maryland) | — | That jurisdiction's official sources; rules differ by city, county and state | not checked in this build | — |

## 6. Local rules by domain
- **Site and use:** for an actual city parcel use Philadelphia Atlas and L&I, covering use/change-of-use, building, occupancy, health, parking and signage as applicable; for other addresses, the township/municipality or relevant New Jersey authority. A prior permit or map layer is not approval of a new operation. Sources: https://atlas.phila.gov/ ; https://www.phila.gov/departments/department-of-licenses-and-inspections/permits-and-certificates/zoning-permits-and-approvals/ .
- **Taxes and licenses:** verify current sourcing/classification, date, seller or operator facts and address. Philadelphia business and sales/use taxes are distinct requirements; never apply them across the Delaware by analogy. Verify with state and local authorities; never hardcode rates, thresholds or future phase-ins from a past release. Sources: https://www.phila.gov/services/payments-assistance-taxes/taxes/business-taxes/business-taxes-by-type/business-income-receipts-tax-birt/ ; https://www.pa.gov/agencies/revenue/resources/tax-types-and-information/sales-use-and-hotel-occupancy-tax/local-sales-tax .
- **Regulated activities:** identify the actual licensing or inspecting authority for the address and business type, and confirm remaining work or effective dates before promising cost or opening results; a city permit record cannot replace that review.

## 7. Current competition
Use `core/local-playbook.md`. Verify official current locations, hours, eligibility or service territory and local price terms against the buyer's real alternatives. A proposed site, municipal record or broad listing does not prove operation; compare route and time frictions when a bridge or center-city parking changes realistic access.

## 8. Coverage and what remains unknown
Not kept here: baseline local demand, service-time guarantees, catchment overlap, causal marketing effects or a competitor roster. Media assignment and store access are different units, and a state/county line is no evidence against spillover. Request actual origin, exposure and operating outcome data for the decision.

## 9. Where to look in this market
- **Official geography:** Census/OMB, the referenced BLS series and DVRPC for their own footprints; ACS, OnTheMap and QCEW with matched units.
- **Access and regulation:** agency maps and schedules, actual municipal/state permit and tax authorities, and dated official climate observations.
- **Operating evidence:** current official company listings and actual completed service/visit origins, hours, cost, returns and margin where material. Never transmit private records in a search or URL.
