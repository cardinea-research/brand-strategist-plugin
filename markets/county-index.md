# County lookup (routing only)

Routing only. A row sends a question to a market file. It never shows that a county is in a DMA, and no reply may cite this file for that.

When a place is named and no matching word in the registry fits, search this file for the county that place lies in, with its state; never read it whole. A row routes only when the state matches too, because many county names repeat across states. If they gave no state, say which state you assume. A row found opens the market file under the market-match rule (business or decision geography, not a passing mention). No row found means there is no built market file for that place: go on with the lighter read.

Each row names its source group. The provenance table gives, for each group, the source, the date the source was published, the date it was last opened and whether the rows were verified against it. A row is only as recent as its group's publication date. Opening an old source again changes its access date, never its publication date, and does not make its rows up to date. A secondary TV market list is unverified and is not a DMA definition.

The maintainer refreshes every row against the current public lists every 3 months and records the result in the provenance table.

## Provenance

| Source group | Source | Source publication date | Access date | Status |
| --- | --- | --- | --- | --- |
| WA-MSA | OMB Bulletin No. 23-01; Census Bureau July 2023 delineation file, CBSA 42660 | July 21, 2023 | November 15, 2026 | Verified at refresh against the publisher's latest edition |
| WA-DMA | Secondary TV market (DMA) county lists named in `markets/seattle-tacoma.md`, section 1 | not recorded | not recorded | Not re-verified. No newer public source found at refresh on November 15, 2026; rows carried from the market file |
| NY-MSA | OMB Bulletin No. 23-01; Census Bureau July 2023 delineation file, CBSA 35620 | July 21, 2023 | November 15, 2026 | Verified at refresh against the publisher's latest edition |
| NY-DMA | Two secondary TV market (DMA) county lists named in `markets/new-york.md`, section 1 | 2016 (one list); seasons through 2024-2025 (the other) | not recorded | Not re-verified. No newer public source found at refresh on November 15, 2026; rows carried from the market file |
| LA-OEWS | BLS [May 2025 OEWS metro area definitions](https://www.bls.gov/oes/2025/may/msa_def.htm), Los Angeles–Long Beach–Anaheim section | May 2025 data vintage; page publication date not used | November 19, 2026 | Verified two listed counties; routing only |
| CHI-CMAP | CMAP [regional service area](https://cmap.illinois.gov/about/), Our region | Not stated | November 19, 2026 | Verified seven full counties; partial adjacent counties omitted; routing only |
| DFW-BLS | BLS [Dallas-Fort Worth area employment, May 2025](https://www.bls.gov/regions/southwest/news-release/areaemployment_dallasfortworth.htm), Area definitions | May 2025 reference period; July 21, 2023 OMB delineation | November 19, 2026 | Verified four selected counties within broader metro; routing subset only |
| PHX-OEWS | BLS [May 2025 OEWS metro area definitions](https://www.bls.gov/oes/2025/may/msa_def.htm), Phoenix–Mesa–Chandler section | May 2025 data vintage; page publication date not used | November 19, 2026 | Verified two listed counties; routing only |
| ATL-ARC | ARC [2026 UPWP, p. 5](https://cdn.atlantaregional.org/wp-content/uploads/2026-arc-upwp-20260311-2.pdf), ARC Planning Boundaries, Regional Commission role | Revised March 2026, program title for 2026 | November 19, 2026 | Verified five of eleven commission counties; routing only |
| HOU-OEWS | BLS [May 2025 OEWS definitions](https://www.bls.gov/oes/2025/may/msa_def.htm), Houston-Pasadena-The Woodlands section | May 2025 data vintage; page publication date not used | November 19, 2026 | Verified three counties within listed metro; routing only |
| BAY-MTC | MTC [What Is MTC?](https://mtc.ca.gov/about-mtc/what-mtc), Nine Bay Area Counties | Page date not used | November 19, 2026 | Verified five of nine planning counties; routing only |
| PHL-DVRPC | DVRPC [About](https://www.dvrpc.org/about/), Pennsylvania county members | Page date not used | November 19, 2026 | Verified five PA county members; no NJ rows added; routing only |

## Rows

| County, ST | Market file | Basis | Rules note | Source group |
| --- | --- | --- | --- | --- |
| Chelan County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Clallam County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Douglas County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Grays Harbor County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Island County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Jefferson County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| King County, WA | `markets/seattle-tacoma.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | WA-MSA; WA-DMA |
| Kitsap County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Lewis County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Mason County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Pacific County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Pierce County, WA | `markets/seattle-tacoma.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | WA-MSA; WA-DMA |
| San Juan County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Skagit County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Snohomish County, WA | `markets/seattle-tacoma.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | WA-MSA; WA-DMA |
| Thurston County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Whatcom County, WA | `markets/seattle-tacoma.md` | Secondary TV market (DMA) list, unverified | — | WA-DMA |
| Fairfield County, CT | `markets/new-york.md` | Secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-DMA |
| Bergen County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Essex County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Hudson County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Hunterdon County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Middlesex County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Monmouth County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Morris County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Ocean County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Passaic County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Somerset County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Sussex County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Union County, NJ | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-MSA; NY-DMA |
| Warren County, NJ | `markets/new-york.md` | Secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-DMA |
| Bronx County, NY | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | NY-MSA; NY-DMA |
| Dutchess County, NY | `markets/new-york.md` | Secondary TV market (DMA) list, unverified | — | NY-DMA |
| Kings County, NY (Brooklyn) | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | NY-MSA; NY-DMA |
| Nassau County, NY | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | NY-MSA; NY-DMA |
| New York County, NY (Manhattan) | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | NY-MSA; NY-DMA |
| Orange County, NY | `markets/new-york.md` | Secondary TV market (DMA) list, unverified | — | NY-DMA |
| Putnam County, NY | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | NY-MSA; NY-DMA |
| Queens County, NY | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | NY-MSA; NY-DMA |
| Richmond County, NY (Staten Island) | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | NY-MSA; NY-DMA |
| Rockland County, NY | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | NY-MSA; NY-DMA |
| Suffolk County, NY | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | NY-MSA; NY-DMA |
| Sullivan County, NY | `markets/new-york.md` | Secondary TV market (DMA) list, unverified | — | NY-DMA |
| Ulster County, NY | `markets/new-york.md` | Secondary TV market (DMA) list, unverified | — | NY-DMA |
| Westchester County, NY | `markets/new-york.md` | Metropolitan area list; also on the secondary TV market (DMA) list, unverified | — | NY-MSA; NY-DMA |
| Pike County, PA | `markets/new-york.md` | Secondary TV market (DMA) list, unverified | Out of state for this file: rules differ; not checked | NY-DMA |
| Los Angeles County, CA | `markets/los-angeles.md` | BLS statistical metro; routing only | — | LA-OEWS |
| Orange County, CA | `markets/los-angeles.md` | BLS statistical metro; routing only | — | LA-OEWS |
| Cook County, IL | `markets/chicago.md` | CMAP full planning county; routing only | — | CHI-CMAP |
| DuPage County, IL | `markets/chicago.md` | CMAP full planning county; routing only | — | CHI-CMAP |
| Kane County, IL | `markets/chicago.md` | CMAP full planning county; routing only | — | CHI-CMAP |
| Kendall County, IL | `markets/chicago.md` | CMAP full planning county; routing only | — | CHI-CMAP |
| Lake County, IL | `markets/chicago.md` | CMAP full planning county; routing only | — | CHI-CMAP |
| McHenry County, IL | `markets/chicago.md` | CMAP full planning county; routing only | — | CHI-CMAP |
| Will County, IL | `markets/chicago.md` | CMAP full planning county; routing only | — | CHI-CMAP |
| Collin County, TX | `markets/dallas-fort-worth.md` | Selected BLS statistical metro county; routing only | — | DFW-BLS |
| Dallas County, TX | `markets/dallas-fort-worth.md` | Selected BLS statistical metro county; routing only | — | DFW-BLS |
| Denton County, TX | `markets/dallas-fort-worth.md` | Selected BLS statistical metro county; routing only | — | DFW-BLS |
| Tarrant County, TX | `markets/dallas-fort-worth.md` | Selected BLS statistical metro county; routing only | — | DFW-BLS |
| Maricopa County, AZ | `markets/phoenix.md` | BLS statistical metro; routing only | — | PHX-OEWS |
| Pinal County, AZ | `markets/phoenix.md` | BLS statistical metro; routing only | — | PHX-OEWS |
| Clayton County, GA | `markets/atlanta.md` | Selected ARC Regional Commission county; routing only | — | ATL-ARC |
| Cobb County, GA | `markets/atlanta.md` | Selected ARC Regional Commission county; routing only | — | ATL-ARC |
| DeKalb County, GA | `markets/atlanta.md` | Selected ARC Regional Commission county; routing only | — | ATL-ARC |
| Fulton County, GA | `markets/atlanta.md` | Selected ARC Regional Commission county; routing only | — | ATL-ARC |
| Gwinnett County, GA | `markets/atlanta.md` | Selected ARC Regional Commission county; routing only | — | ATL-ARC |
| Fort Bend County, TX | `markets/houston.md` | Selected BLS statistical metro county; routing only | — | HOU-OEWS |
| Harris County, TX | `markets/houston.md` | Selected BLS statistical metro county; routing only | — | HOU-OEWS |
| Montgomery County, TX | `markets/houston.md` | Selected BLS statistical metro county; routing only | — | HOU-OEWS |
| San Francisco County, CA | `markets/san-francisco-oakland-san-jose.md` | Selected MTC planning county; routing only | — | BAY-MTC |
| Alameda County, CA | `markets/san-francisco-oakland-san-jose.md` | Selected MTC planning county; routing only | — | BAY-MTC |
| Contra Costa County, CA | `markets/san-francisco-oakland-san-jose.md` | Selected MTC planning county; routing only | — | BAY-MTC |
| San Mateo County, CA | `markets/san-francisco-oakland-san-jose.md` | Selected MTC planning county; routing only | — | BAY-MTC |
| Santa Clara County, CA | `markets/san-francisco-oakland-san-jose.md` | Selected MTC planning county; routing only | — | BAY-MTC |
| Philadelphia County, PA | `markets/philadelphia.md` | Selected PA DVRPC planning county; routing only | — | PHL-DVRPC |
| Bucks County, PA | `markets/philadelphia.md` | Selected PA DVRPC planning county; routing only | — | PHL-DVRPC |
| Chester County, PA | `markets/philadelphia.md` | Selected PA DVRPC planning county; routing only | — | PHL-DVRPC |
| Delaware County, PA | `markets/philadelphia.md` | Selected PA DVRPC planning county; routing only | — | PHL-DVRPC |
| Montgomery County, PA | `markets/philadelphia.md` | Selected PA DVRPC planning county; routing only | — | PHL-DVRPC |
