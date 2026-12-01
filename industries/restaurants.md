# Restaurants: common, counter service and table service

*Definitions are reusable; current empirical and legal claims require the applicable source check.*

## At a glance
- Covers: quick-service, fast-casual, drive-thru and counter-service restaurants and coffee, alongside casual dining, family dining, polished casual, fine dining and restaurant-led bar service. Not a standalone bars or other-industry file.
- Read first: "Speak the industry", "Measures here", "Both directions in restaurants" and "How the core's neutral terms read for restaurants"; then the format, segment and decision sections that apply.
- Traps this file flags first: national chain results are not local demand; higher sales are not necessarily more people; higher checks are not necessarily higher prices; fewer items per order are not fewer visits. The rest are in "Common traps".
- Sources read: source date not recorded.
- This block is a pointer, not a summary: it never replaces the sections it names.

## Contents

Sections are listed in file order; read them by heading. Subsections are listed after their section.

| Section |
| --- |
| At a glance |
| Scope and formats |
| Speak the industry |
| Counter service |
| Table service |
| Capacity and turns |
| Reservations, alcohol and relationship economics |
| Format notes by decision |
| Outdoor and street seating |
| Local media for a multi-unit footprint |
| Both directions in restaurants |
| How the core's neutral terms read for restaurants |
| Measures here |
| Which decision family answers which question |
| Who competes for the occasion |
| Segment map, trend checklist and differentiation (on demand) |
| Regional drivers that matter most for restaurants |
| Diagnostic questions |
| Local industry data queries |
| Local checks for restaurants in any market |
| Industry rules |
| Trade sources and their limits |
| Common traps |
| Source routes for admitted definitions |
| What this file leaves out |

## Scope and formats
Quick-service, fast-casual, drive-thru and counter-service restaurants and coffee are in scope, alongside casual dining, family dining, polished casual, fine dining and restaurant-led bar service. This is not a standalone bars or other-industry file. Service format, cuisine, price position, occasion and ordering/fulfillment channel are separate dimensions. A hybrid operation may need more than one format lens.

Use `core/decisions/` for the relevant family, the guardrails files (`core/guardrails.md`, `-economics.md`, `-evidence.md`) for evidence and economics, and `core/local-playbook.md` for live competition. Market-specific rules and geography belong in the market file for their towns (`modules.md` lists the built ones); their restaurant implications are evaluated here. Counter and table service share a core, not identical operating assumptions.

## Speak the industry
- **Checks/tickets, orders, covers, parties, visits and people:** a check is a bill, an order is a recorded order under the system's rules, and a cover is a guest served during a visit. A party may split checks; one person can make several orders or visits. Distinguish booked/expected covers from seated/served covers, and any of those from unique customers. “Traffic” means what the source defines, not automatically transactions or physical people.
- **Average check:** define included sales and the denominator. For the same included sales and counts, sales/checks = sales/covers × covers/checks. Covers/checks is not automatically party size. Validate guest-count capture: some POS systems default to one guest per order unless corrected [R1–R4].
- **Company-defined metrics:** Olive Garden's FY2026 disclosure in Darden's filing defines “average check per person” using entrées sold. The Cheesecake Factory's FY2025 filing reports an “average check for each customer, including beverages and desserts” but the cited passage does not say how takeout and delivery orders enter that customer count; check the filing's definitions before assuming either way. Preserve the company, channel and operating definition; neither becomes a universal per-person or per-ticket benchmark [R2–R3].
- **Price and mix:** a check can change through price, quantity, item mix, discounts, rewards, channel and party/check composition. Do not call it a menu-price change unless those are separated.
- **Same-store sales:** apply each issuer's own comparability rule, including store age, closures, remodels and relocations; no universal store-age threshold.
- **Dayparts and occasions:** breakfast, lunch, snack, dinner and late night are clock periods. The need or occasion, such as a quick work lunch or celebration, is distinct.
- **Ordering versus fulfillment:** cashier, kiosk, own app/site and third-party marketplace are ordering channels; dine-in, pickup, curbside, drive-thru and own/third-party delivery are fulfillment modes. Keep the two dimensions separate.
- **Menu price, customer outlay and revenue:** separate menu sales, discounts/refunds, collected tax, voluntary tips, mandatory charges and employee allocations. Reconcile recognized revenue to the operator's accounting policy. Mandatory charges are not automatically excluded from revenue; their gross amount is not contribution. Tips are not restaurant profit; taxability alone does not settle accounting recognition [R3]; the jurisdiction's own rules are in the market file.
- **System sales versus company revenue:** franchised-unit sales belong to system sales; company revenue may include royalties and company-operated sales. Do not mix the universes.
- **Physical access and throughput:** realistic access, hours, coverage and capacity can constrain demand served even when brand awareness holds. State the unit of throughput: orders, covers or parties per period.
- **Who controls the lever:** franchise and management arrangements may split price, staffing, menu and marketing authority. Check actual authority rather than assuming it.
- **Unit economics:** contribution, fixed commitments, capital and cash timing, not just food/labor percentages. Use `core/guardrails-economics.md`, “Money, units and economics.”
- Explain QSR, fast casual, value menus, bundles, LTOs and loyalty naturally. Service format does not guarantee a price tier, ingredient quality or consumer motivation.

## Counter service
Orders/checks, queue and fulfillment time, accuracy, abandonment, attachment, order size and channel economics often help diagnose the decision. Confirm what the operator records and which measures matter. A drive-thru bottleneck, delivery fee or app reclassification can resemble a brand-demand problem. Fast-casual and QSR price ladders overlap; use actual local alternatives, not a format label as proof of value.

## Table service
Use covers, parties, checks, seating, course/service cycle, reservations/walk-ins and food/beverage mix when they matter. They are not automatically available or accurate merely because a POS or reservation system exists. Assess the specific brand's service promise and occasion, not a universal assumption that speed, price or loyalty matters less.

### Capacity and turns
Available seat-hours = the sum of available seats × hours available over stated intervals. RevPASH = defined dining-room revenue / those available seat-hours. Match revenue's inclusions and period, and do not mix off-premise sales into a dining-room capacity denominator.

State whether turns refer to tables or seats and to an hour or a whole service period. Table turns do not silently become seat turns. An idealized maximum is seats × service-period hours / service-cycle hours, with full utilization assumed. It is a model, not observed capacity or guaranteed covers: party/table fit, empty seats, resets, staffing, kitchen capacity, pacing and demand constrain it. Observation and operational logs can help; POS is not the only method. AUV alone does not identify spare capacity or turns [R5].

### Reservations, alcohol and relationship economics
- Separate reservation requests, accepted bookings, booked parties/covers, seated/served covers, cancellations, no-shows and walk-ins. Define the denominator of each rate. Evaluate deposits, cancellation terms, commissions, acquisition, displaced demand and service capacity using actual terms, not default no-show or conversion rates.
- Alcohol can change revenue mix, contribution, staffing, occasion and licensing exposure. Use the actual mix, costs, age/service requirements and current local rules; do not infer alcohol economics from a full-service label. A tavern-class license, where a market has one, is not interchangeable with restaurant-led bar positioning.
- Evaluate points, recognition, reservations access, CRM and gift cards against observed occasions, frequency, incremental behavior and cost. No universal “gifts instead of points” rule. Gift-card cash, liability, redemption revenue and breakage are different; activations or balances do not prove new customers [R2, R11].
- Use the market directory to check applicable workplace, tip/service-charge, scheduling, tax and licensing rules. Do not infer legal coverage from the metro name or the brand's format.

## Format notes by decision
Use these only when they can change the decision; they are not a universal data intake:
- Families 1–2: separate category/brand movement from format and channel mix, recorded covers/checks, capacity, access and measurement.
- Families 3–4: choose occasion and promise; test whether the format can deliver them. Party size and visit purpose may matter without being known from demographics.
- Families 5–7: check relevant reach and the path to booking, walk-in or later visit. A campaign can affect an occasion after exposure; bundle attribution follows `core/guardrails-evidence.md`, “Identify the effect being claimed”.
- Families 8–9: price/value and menu choices need the actual sales base, food/beverage mix, charges, substitution, labor and capacity effects.
- Families 10–11: identify the constrained resource and network economics; a busy dining room, full booking sheet or high AUV does not alone show incremental unmet demand.
- Families 12–14: distinguish identified histories and self-selection; choose feasible research only if it can change the decision.

### Outdoor and street seating
- Count sidewalk, roadway, parklet or patio seats as a separate, conditional capacity line, never in the base case from opening day. Three kinds of limit apply, each from the city's current official source: the outer limit the law sets (the latest hour or longest season it allows); tighter limits from the permit or license, the site (curb length, travel lane, setbacks), the season, weather suspensions or a rule still pending; and the time to get the permit (hearings, review queues). Say which are final and which are proposed.
- Use that city's own law, rule notice and processing data (its market file's local rules, when `modules.md` lists one) and the decision's own dates. Don't carry a closing hour, season or permit time from one city to another, or into advice where outdoor seating doesn't bear on the decision.
- Redo the site or unit math on indoor seats alone, then show what the outdoor seats add once permitted, inside the allowed hours and season, after fees, build and winter costs. For a lease, a rent step or contingency tied to the permit is a normal ask.

### Local media for a multi-unit footprint
- When the stores cluster in part of a TV market, compare cost per impression inside their trade areas, not the market-wide rate: the trade areas' share of the market's households sets how much of a broadcast buy is waste. Name the middle options: cable or addressable zones built from ZIP codes, and a station's own ZIP-targeted streaming.
- When they give a budget, their footprint and the rates and ask how to split it, give a concrete starting split in a short table (line, dollars, share, what it does) with a small reserve to move on early results. A missing vendor quote makes only that vendor's line conditional (state the price it would have to beat); it is not a reason to withhold the rest of the split. Give the measurement design (matched trade areas or a holdout) in one line.

### Both directions in restaurants
When you apply a rule, threshold, cost or gain to one side of a pair, apply it to the other side, or say in one line why the other side does not arise (`core/guardrails.md`, "Both directions"). The pairs that usually matter here:
- **Daypart expansion** (family 4): orders the new daypart takes from existing dayparts, and orders it serves that no existing daypart did; kitchen, labor and seat capacity it uses, and what that pushes out of peak service.
- **Menu items** (family 9): an item that replaces another item's sales, and one that brings an added occasion or attached items into the basket; time at the bottleneck station an item uses at peak, and time a cut frees.
- **Ordering and fulfillment** (family 10): orders moved into delivery, app or kiosk, and orders moved out of direct or dine-in; peak, when delivery orders can displace higher-contribution direct orders, and off-peak, when spare kitchen capacity can make them attractive; the channel's contribution after its actual fees, refunds and packaging, against that of the channel the order would have used.
- **New units** (family 11): sales a new unit takes from existing units, and demand it serves that capacity-constrained units could not; who can reach the site at lunch against dinner; the early period against the mature one; a few trial units against the whole system.
- **Reservations and table capacity:** covers that booking terms (deposits, cancellation terms, platform commissions) secure or bring, and bookings, walk-ins or seat-hours they turn away or leave empty at peak; judge both on the actual terms, not default no-show or conversion rates ("Reservations, alcohol and relationship economics").
- **Franchised systems:** a cost or gain on the company side, and the same item where it falls on operators; system sales against company revenue ("Speak the industry").

### How the core's neutral terms read for restaurants

For restaurant questions, use these readings where relevant to interpret the core's neutral terms in familiar restaurant language. Each names the core text it reads:
- **Counted units** (`core/guardrails-economics.md`, "Scope, denominators and funded plans"; `core/decisions/04-who-and-when-to-grow.md`, family 4; `core/conversation.md`, section 5): receipts are checks or tickets, people served are covers, groups are parties; use "Speak the industry" above.
- **Transaction value and list price** (`core/guardrails-evidence.md`, "Causes and timing" and `core/guardrails-economics.md`, "Money, units and economics"; `core/guardrails-economics.md`, "Price and other costly decisions"): the average check is the transaction value; the menu price is the list price; a range change is a menu change; food costs are one category of input costs; the product mix for a purchasing question is the menu mix.
- **Reclassification** (`core/guardrails-evidence.md`, "Causes and timing"; `core/decisions/10-channel-service-and-experience.md`, family 10): digital sales rising when a loyalty program starts counting scanned in-store purchases as digital; Sweetgreen's annual report describes this.
- **Sub-category examples** (`core/method.md`, section 1): a value-meal war hits burgers and chicken differently from pho or teriyaki; coffee price swings hit drive-thru coffee, not burgers.
- **Category entry points** (`core/method.md`, sections 2 and 11; `core/method-strategy.md`, section 3, on demand): a quick weekday lunch near work, feeding the kids after practice, a late-night craving, something warm on a rainy day, a cheap meal before payday, a drive-thru on the commute; "considered" is the short list when someone's hungry in that moment; the interview question reads "on the short list for a quick weekday lunch, or only for a craving?".
- **Channels by job** (`core/method.md`, sections 10 and 11; `core/method-strategy.md`, section 6, on demand): menu-board and packaging build the link to entry points and assets; delivery-app placement and ratings and drive-thru and storefront signage win the moment of choice; menu-board or app text is the move that needs little added cash; delivery-app ads are a channel to test.
- **Daypart and product decisions** (`core/decisions/04-who-and-when-to-grow.md` and `core/decisions/09-menu-and-product.md`, families 4 and 9): kitchen and equipment capacity, menu and prep complexity before a daypart expansion; an item that slows the line at peak; time at the bottleneck station and a constrained prep step; prep time at peak; kitchen complexity in stated preference.
- **Channels and delivery** (`core/decisions/10-channel-service-and-experience.md`, family 10; `core/guardrails.md`, "Their operation"): ordering channels are cashier, kiosk, app, website and marketplace; fulfillment modes are dine-in, pickup, drive-thru and own or third-party delivery; spare kitchen capacity is what makes delivery attractive off-peak; prep-time settings are a capacity control; menu markups are the platform price markups; prep steps and kitchen capacity are facts not to invent.
- **Access by daypart** (`core/decisions/11-new-location-entry-and-cannibalization.md`, family 11): who can reach a site at lunch against dinner.
- **Competitive response** (`core/decisions/13-competitive-response.md`, family 13): the packaged-goods reaction study is direction for promotions and advertising, not restaurants or new entry; rivals by occasion are in "Who competes for the occasion" below.
- **Local reads** (`core/local-playbook.md`, sections 1, 2 and 5 and "What the ranking does and does not mean"; `core/regional-lens.md`): search their sub-category plus each town, for example "teriyaki [town]" or "drive-thru coffee [town]"; the moments others win include the quick weekday lunch, the commute coffee and the family dinner; the local licensing and inspection records are the health department's permit and inspection data, and a first inspection may be a new owner, not a new restaurant; "getting around" includes drive-thru versus walk-in; local traditions include food traditions; the brand's own site shows its menu.
- **Lighter spots** (`core/decisions/00-how-to-use.md`, "Lighter spots"): catering is covered more lightly than the families.

## Measures here
The four funnel measures (`core/method.md`, section 2) read as follows for restaurants. The period is the one this plugin uses, chosen by its owner; it is not a published standard. A brand that reports a different period is read on its own period, named. Every statement of Chosen or Repeated names the act, the period and the base.
- **The act:** one visit or order: eating at the brand or ordering from it, through any ordering channel and any fulfillment mode.
- **The period:** the past four weeks.
- **Known (awareness):** the share of category buyers who know the brand; say whether it was prompted or unprompted.
- **Considered (consideration):** the share of category buyers who would consider the brand at their next visit or order, or for a stated occasion. It has no standard formula, so name the question wording and the base.
- **Chosen (past-period usage):** the share of category buyers with at least one visit or order in the past four weeks.
- **Repeated (frequency):** the number of visits or orders per buyer in those same four weeks. It is a count over that period, not a second, shorter window. Read it from identified customer histories, with their coverage stated, or from a survey question that asks for the count. A survey count over four weeks is a recalled count, so say so, and prefer identified histories where coverage allows.
- **Counted units:** checks or tickets, orders, covers, parties and visits are different counts ("Speak the industry"). Name the one a report uses before reading Chosen or Repeated from it; sales totals do not place a brand in a stage.
- The gap between consideration and past-period usage points to the Chosen stage. Same respondents alone do not make it a conversion rate: prospective consideration and earlier usage have different time directions; conversion needs a linked eligible cohort and correctly ordered windows (`core/guardrails.md`, "What people think"). A fall in Chosen or in Repeated says where to look, not why.
- [inference] Why four weeks: a year would likely count most category buyers as recent buyers of a large brand and show little movement, and a week is short enough that a brand's occasional buyers would drop out of Chosen in most weeks. Four weeks sits between, and every four-week period holds the same number of each weekday.

## Which decision family answers which question
- Menu and basket (attach, substitution, contribution, throughput at peak): `core/decisions/09-menu-and-product.md`, family 9.
- Service and throughput (waits, accuracy, capacity, abandonment by shift): family 10, and family 2 when sales are soft.
- Pricing and value (net realized check, contribution, value tiers, promotions): family 8.
- Ordering versus fulfillment (digital growth, delivery economics, reclassification): family 10.
- Unit portfolio and cannibalization (network contribution, access by daypart): family 11.
- Daypart expansion (occasion demand, labor, capacity, displacement): family 4.
- Franchise authority and execution (operator variance, who controls the lever): family 2 and `core/method.md`, section 7.
- Creative and occasion: families 4 and 6. Media incrementality: families 5 and 7.

## Who competes for the occasion
Competitors are set by occasion, not menu type: a coffee shop, a teriyaki counter, grocery prepared food, a convenience store and cooking at home can all compete for the same weekday lunch or commute stop. Build the set live (`core/local-playbook.md`).

## Segment map, trend checklist and differentiation (on demand)

These three sections are in `industries/reference/restaurants-segments-and-trends.md`. Open it only when:
- the decision turns on which sub-category or occasion the brand competes in, or who the substitutes are: read "Segment map", only the segment that applies and "Using the map";
- the question is which trends matter to this brand: read "Trend checklist";
- the decision is what the brand should stand for or how it differs: read "What differentiation looks like here".

Always, without opening it: in the first substantive answer, state the working segment or format when it is inferred or materially ambiguous, so they can correct it; do not re-ask a segment they already gave. Verify current competitors, prices, costs and openings live; never name them from a stored map or from memory.

## Regional drivers that matter most for restaurants
- **Local prices and wages**: restaurant prices and minimum wage move faster in some metros; value means something different there.
- **Income and household make-up**: read the geography that matches the decision, keeping local differences visible. A combined figure across areas is fine when it's built correctly (counts summed, rates from their own numerators and denominators, weights that suit the decision, such as households or population in the trade area); medians are never averaged (`core/regional-lens.md`).
- **Ethnic make-up and food traditions**: what cuisines and flavors are familiar locally. Never treat it as brand preference.
- **Climate and seasons**: a hypothesis to test, not a rule. Wet or cold months may move orders from dine-in toward drive-thru and delivery and may make warm items or indoor occasions relevant; summer and drier weather may lift patios and late dayparts and may make events, walk-up or cold drinks relevant. Say it as a hypothesis unless the brand's own sales by month and channel, or a published local source, shows it.
- **Getting around**: also a hypothesis. Car-heavy suburbs may lean to drive-thru, and dense, transit-heavy areas to walk-in and delivery. Say it as a hypothesis unless commute or channel data for that area supports it.
- **Local rules**: delivery-worker pay, beverage taxes, packaging rules.
- **Visitors and conventions**: for destination and fine-dining units, visitor, convention and hotel-demand data, where a downtown association or tourism body publishes it, can be a driver. Treat it as a hypothesis until the brand's own local-against-visitor mix shows it.
- **Office attendance**: weekday lunch and after-work occasions near offices may follow office attendance. Where an office-attendance series is published for the area, read it live and test unit-level daypart mix against it, not against national casual-dining trends.

## Diagnostic questions

- **Traffic or check:** "Is the slowdown fewer transactions, or the same number of transactions at a lower average check? Check whether your POS definitions and records can split that." (Use “Speak the industry” above; transactions do not automatically count visits or people.)
- **Who's missing:** "Is it fewer new guests, or regulars coming less often?" Loyalty or app data that identifies customers can split guests new to those records from returning ones (new to the app isn't always new to the brand); anonymous punch cards and stamp counts can't (`core/guardrails-evidence.md`, "Causes and timing").
- **Why they left:** "Do you know why lapsed regulars stopped coming: price, a new place nearby, a move, the commute?"
- **Price room:** "Did recorded demand change around past price rises, and what else changed? How far can you go before guests trade down?"
- **Value against rivals:** "Do people near your stores see you as better or worse value than [the rivals you found]?"
- **The moment:** "Which moments are you winning: the quick weekday lunch, the family dinner, the late-night craving?"
- **Daypart or channel:** "Which daypart or channel moved?"
- **Other explanations:** before prescribing a value or awareness fix, name the other plausible causes (new rivals nearby, hours or staffing, speed, delivery fees or availability, a changed commute, lapsed regulars' own reasons) and what would tell them apart.

**Table service**, when the brand seats guests:
- **Parties, guests or spend:** "Is it fewer parties, smaller parties, or less spent per party or per guest, as your point-of-sale and reservation systems define them? Check whether they can split that." (A check, a party and a guest are different counts; covers, reservation and waitlist data may not exist or be reliable for this brand.)
- **Booked or walk-in:** "Has booked demand moved differently from walk-ins, and are you turning parties away at peak?"
- **Drinks by daypart:** "Has drink attach moved, and in which dayparts?"
- **Pay model:** "How are service staff paid here (tips, a service charge, or prices that include service), and how is that shown on the menu and receipt?"
- **Locals or visitors:** where tourism, conventions or events are plausible, "Do you know your local against visitor share, and has it moved?"

### Local industry data queries
For a local format comparison, NAICS 722511 (full-service), 722513 (limited-service) and 722515 (snack/nonalcoholic-beverage bars) are candidate code routes, not cuisine or price-tier definitions. Verify the classification version and actual dataset coverage in Census Business Patterns, license datasets or the sales query used. Do not assume an inspection dataset has NAICS or infer service format from seating/risk fields alone. The Census definition route is https://www.census.gov/naics/?details=722515&input=7225&year=2022 . For a state revenue department's taxable-sales query, use the market file's “Where to look in this market” (when `modules.md` lists one): query formats separately on identical geography/period/tax basis and inspect suppression before comparing. A broad industry denominator cannot establish a narrow cuisine's share.


### Local checks for restaurants in any market
Use only checks that could change the decision: applicable workforce, tax, food-service and alcohol rules; realistic access and service capacity; direct and occasion substitutes with verified status; residents, workers, visitors and event/seasonal mix; and the actual ordering, delivery and reservation terms. Use the relevant official/local sources, not one built market's rules as defaults elsewhere. These are lookup dimensions, not a mandatory data intake or a new maintained market file.


## Industry rules
- Menu nutrition or health claims need a reliable, substantiated basis under the rules that apply. For U.S. restaurant foods, FDA's rule (21 CFR 101.10, read at the eCFR) allows nutrient databases, cookbooks, analyses or other reasonable bases; don't say a lab analysis is the only route. Point to the official source; this isn't legal advice.
- Verify the current applicable food-claim rule at https://www.ecfr.gov/current/title-21/chapter-I/subchapter-B/part-101/section-101.10 . Requirements depend on the claim, operation and jurisdiction.
- For workforce, tips/service charges, tax, alcohol, accessibility or food-safety consequences, identify the relevant jurisdiction and official regulator, then check coverage and effective date. This module does not supply legal rates or advice.
- Jurisdiction-specific requirements and tax treatment (tips, service charges, selling price) live in the market file for a built market; they are not national defaults. Verify their current applicability; use the market file for local source routes.

## Trade sources and their limits
Open the relevant original source; this directory does not make its figures current.
- National Restaurant Association and applicable state associations: operator/category context; inspect population and methods.
- Circana, Placer.ai, Technomic and POS-platform releases: selected panels with metric-specific coverage; not the whole market.
- Company filings, releases and calls: the company's definitions and claims, not transferable norms. Trade press, including Nation's Restaurant News, Restaurant Business and QSR Magazine, can point to current developments.
- BLS food-away-from-home and the available service-category series: check actual geography and definitions; the market CPI is not the operator's prices.
- **OpenTable:** its industry view covers seated diners from online reservations at active participating restaurants; weekday/week comparison and selected displayed regions. It does not cover all demand, walk-ins or an operator's no-show rate, and is not adjusted for holidays, tourism, events, weather or disasters. Do not assume a fixed matched panel [R6].
- **Toast tips:** the cited methodology uses eligible tipping-enabled merchants and card/digital transactions where a tip was added, excludes cash and zero-tip transactions, includes taxes/fees in its rate base, and can reflect merchants entering/leaving. Check the current methodology for the exact metric used [R7].
- **Table service additions:** FSR Magazine for full-service trade news; Black Box Intelligence's public commentary (its participating operators only); NIQ and Circana public releases on on-premise alcohol (their own panels). Each describes its own sample, not the industry.
- **Full-service filers:** the newest quarter's filings and releases from the full-service chains relevant to the case (for example Darden, Brinker, Texas Roadhouse, Dine Brands, The Cheesecake Factory, First Watch, Bloomin' Brands), each as the company's claim under its own definitions.
- **Franchised peers:** a franchise disclosure document's Item 19, read through the state franchise registries that publish it, is the franchisor's own financial performance representation, with its own population and basis. Not every franchisor makes one.
- **What evidence to seek for a restaurant question:** official rule and rate pages (labor, revenue, liquor, health); company filings and releases for the newest quarter, as the company's claim; trade press, attributed; local inspection, license and taxable-sales records and local news; review and search signals, labeled. This order is a starting point subordinate to `core/local-playbook.md`, “Ranking sources”: claim-fit governs. Two to six opened pages may be typical, but there is no mandatory page count.

## Common traps
National chain results are not local demand; higher sales are not necessarily more people; higher checks are not necessarily higher prices; fewer items per order are not fewer visits. A health or menu trend is not what this brand's customers want without relevant evidence. Promotion redemption, digital growth and member frequency do not by themselves show incrementality. Say what a promotion is intended to buy, such as trial or an added occasion, and what it does not establish, such as repeat demand or sustained growth; verify whether it adds behavior rather than rewards it. Fit the plan to the operator's resources without assuming a minimum scale.

For table service and any cross-company comparison, also watch for: comparing checks across companies or channels whose denominators differ (entrées sold, checks, parties, guests) without matching the definitions; reading an off-premises traffic share as a sales share, or the reverse; comparing sales per square foot across chains that may count patio or seating space differently; comparing a 53-week year with a 52-week one, or two chains' comps built on different definitions; treating one vendor's panel (Toast, OpenTable, Placer.ai) as the industry; reading a service charge as a tip, or a tip level as a wage; and placing a brand by old trade check-average bands instead of its own current disclosures.

## Source routes for admitted definitions
[R1] OpenTable, cover definition: https://www.opentable.co.uk/restaurant-solutions/resources/restaurant-cover-meaning/
[R2] Darden annual filing, check denominator and gift accounting: https://www.sec.gov/Archives/edgar/data/940944/000094094426000025/dri-20260531.htm
[R3] Cheesecake Factory annual filing, average-check-per-customer wording and revenue recognition: https://www.sec.gov/Archives/edgar/data/887596/000110465926018643/cake-20251230x10k.htm
[R4] Toast, guest-count capture: https://support.toasttab.com/en/article/Calculate-Guest-Count
[R5] eCornell, restaurant revenue management, service cycle and observation: https://s3.amazonaws.com/ecornell/content/SHA/SHA509/SHA509-video-transcript.pdf
[R6] OpenTable, live industry methodology: https://www.opentable.com/c/state-of-industry/
[R7] Toast, tipping methodology: https://pos.toasttab.com/blog/data/restaurant-tipping-trends
[R11] Leenheer et al., loyalty self-selection research record: https://repub.eur.nl/pub/12168

## What this file leaves out
No maintained competitor roster, current prices, wage rates, market-share estimates, margin defaults, no-show norms, table-turn norms or vendor percentages. No other industry is built here. The enduring definitions and operational questions support live, decision-specific analysis; historical examples are not runtime defaults.
