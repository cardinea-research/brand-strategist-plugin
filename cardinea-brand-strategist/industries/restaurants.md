# Restaurants: common, counter service and table service

*Definitions are reusable; current empirical and legal claims need a source check.*

## At a glance
- Covers: quick-service, fast-casual, drive-thru and counter-service restaurants and coffee, plus casual, family, polished casual and fine dining and restaurant-led bar service. Not a standalone bars or other-industry file.
- Read first: "Speak the industry", "Measures here", "Both directions in restaurants" and "How the core's neutral terms read for restaurants"; then the format, segment and decision sections that apply.
- Traps flagged first: national chain results are not local demand; higher sales are not necessarily more people; higher checks are not necessarily higher prices; fewer items per order are not fewer visits. The rest are in "Common traps".
- Sources read: source date not recorded.
- A pointer, not a summary: it never replaces the sections it names.

## Scope and formats
Service format, cuisine, price position, occasion and ordering/fulfillment channel are separate dimensions; a hybrid may need several format lenses. Use `core/decisions/` for the family, the guardrails files (`core/guardrails.md`, `-economics.md`, `-evidence.md`) for evidence and economics, `core/local-playbook.md` for live competition. Market rules and geography live in the market file for their towns (`modules.md` lists the built ones); restaurant implications are judged here. Counter and table service share a core, not all operating assumptions.

## Speak the industry
- **Checks, orders, covers, parties, visits:** check = bill; order = a recorded order under the system's rules; cover = a guest served. Keep booked and served covers and unique people apart. “Traffic” means what the source defines.
- **Average check:** define included sales and denominator; covers/checks is not automatically party size. Some POS systems default to one guest per order [R1–R4].
- **Company-defined metrics:** Darden's FY2026 filing defines Olive Garden's “average check per person” using entrées sold; The Cheesecake Factory's FY2025 filing reports an “average check for each customer, including beverages and desserts”. Keep company, channel and definition; neither is a universal benchmark [R2–R3].
- **Price and mix:** a check moves with price, quantity, mix, discounts, rewards, channel and party composition; it is a menu-price change only once those are separated.
- **Same-store sales:** each issuer's comparability rule; no universal store-age threshold.
- **Dayparts and occasions:** dayparts are clock periods; the occasion (a work lunch, a celebration) is distinct.
- **Ordering versus fulfillment:** ordering = cashier, kiosk, app/site, marketplace; fulfillment = dine-in, pickup, curbside, drive-thru, delivery. Keep them separate.
- **Menu price, customer outlay and revenue:** separate menu sales, discounts, collected tax, voluntary tips, mandatory charges and employee allocations; reconcile to the operator's accounting policy. A mandatory charge's gross is not contribution; tips are not profit; taxability doesn't settle recognition [R3]; jurisdiction rules are in the market file.
- **System sales versus company revenue:** franchised-unit sales are system sales; company revenue may be royalties plus company-operated sales. Don't mix them.
- **Access and throughput:** access, hours and capacity can cap demand despite awareness; state the unit.
- **Who controls the lever:** franchise or management deals may split price, staffing, menu and marketing authority; check it.
- **Unit economics:** contribution, fixed commitments, capital and cash timing, not just food/labor percentages (`core/guardrails-economics.md`, “Money, units and economics.”).
- Explain QSR, fast casual, LTOs and loyalty naturally. Format doesn't guarantee price tier, quality or motivation.

## Counter service
Queue and fulfillment time, accuracy, abandonment, attachment and channel economics often help; confirm what is recorded. A drive-thru bottleneck, delivery fee or app reclassification can resemble a brand-demand problem. Prove value against real local alternatives.

## Table service
Use covers, parties, checks, seating, service cycle, reservations/walk-ins and food/beverage mix when they matter; a system doesn't make them available or accurate.

### Capacity and turns
Available seat-hours = the sum of available seats × hours over stated intervals; RevPASH = defined dining-room revenue / those seat-hours, off-premise sales kept out. Say whether turns are tables or seats, per hour or per service period. Seats × service-period hours / service-cycle hours is an idealized maximum, not observed capacity. AUV alone doesn't show spare capacity or turns [R5].

### Reservations, alcohol and relationship economics
- Separate requests, bookings, booked and seated covers, cancellations, no-shows and walk-ins, each rate with its denominator. Judge deposits, cancellation terms and commissions on actual terms, not default no-show or conversion rates.
- Alcohol can change mix, contribution, staffing, occasion and licensing exposure; use actual figures and current local rules. A tavern-class license, where one exists, is not interchangeable with restaurant-led bar positioning.
- Judge points, recognition, CRM and gift cards against observed incremental behavior and cost; no universal “gifts instead of points” rule. Gift-card activations don't prove new customers [R2, R11].
- Check workplace, tip/service-charge, scheduling, tax and licensing rules in the market directory; don't infer coverage from the metro name or format.

## Format notes by decision
Only when they can change the decision:
- Families 1–2: separate category/brand movement from format, channel mix, capacity, access and measurement.
- Families 3–4: choose occasion and promise; test whether the format delivers.
- Families 5–7: check reach and the path to a visit; bundle attribution follows `core/guardrails-evidence.md`, “Identify the effect being claimed”.
- Families 8–9: need the actual sales base, mix, charges, substitution, labor and capacity effects.
- Families 10–11: identify the constrained resource; a busy room or high AUV alone doesn't show unmet demand.
- Families 12–14: separate identified histories from self-selection.

### Outdoor and street seating
- Sidewalk, roadway, parklet or patio seats are a separate, conditional capacity line, never in the base case from opening day. Three limits, each from the city's current official source: the legal outer limit (latest hour, longest season); tighter permit, site, season or pending-rule limits; and permit time. Say which are final and which proposed.
- Use that city's own rules (its market file, when `modules.md` lists one), never another city's.
- Do the unit math on indoor seats alone, then show what permitted outdoor seats add after fees, build and winter costs. A lease rent step or contingency tied to the permit is a normal ask.

### Local media for a multi-unit footprint
- When stores cluster in part of a TV market, compare cost per impression inside their trade areas; their share of market households sets the waste. Middle options: ZIP-built cable or addressable zones, ZIP-targeted station streaming.
- Asked to split a budget, give a starting split in a short table (line, dollars, share, what it does) with a small reserve; a missing quote makes only that line conditional. Give the measurement design (matched trade areas or a holdout) in one line.

### Both directions in restaurants
Apply a rule, cost or gain to both sides of a pair, or say in one line why the other side doesn't arise (`core/guardrails.md`, "Both directions"). Usual pairs:
- **Daypart expansion** (family 4): orders taken from existing dayparts and orders none served; capacity pushed out of peak.
- **Menu items** (family 9): an item replacing sales and one adding an occasion; bottleneck time used at peak and freed by a cut.
- **Ordering and fulfillment** (family 10): orders moved into and out of each channel; peak displacement against off-peak spare capacity; contribution after actual fees against the channel the order would have used.
- **New units** (family 11): sales taken from existing units and demand constrained units couldn't serve; lunch against dinner access.
- **Reservations and table capacity:** covers booking terms secure and those they turn away, on actual terms ("Reservations, alcohol and relationship economics").
- **Franchised systems:** company side and operators; system sales against company revenue ("Speak the industry").

### How the core's neutral terms read for restaurants

- **Counted units** (`core/guardrails-economics.md`, "Scope, denominators and funded plans"; `core/conversation.md`, section 5): checks or tickets, covers, parties.
- **Transaction value and list price** (`core/guardrails-economics.md`, "Price and other costly decisions"): average check; menu price; menu mix.
- **Reclassification** (`core/guardrails-evidence.md`, "Causes and timing"): loyalty scans of in-store purchases counted as digital, as Sweetgreen's annual report describes.
- **Sub-category** (`core/method.md`, section 1): a value-meal war hits burgers and chicken, not pho or teriyaki.
- **Category entry points** (`core/method.md`, sections 2 and 11; `core/method-strategy.md`, section 3, on demand): e.g. a quick weekday lunch, a late-night craving, a commute drive-thru.
- **Channels by job** (`core/method.md`, sections 10 and 11; `core/method-strategy.md`, section 6, on demand): menu-board and packaging build links; delivery-app placement, ratings and signage win the moment.
- **Daypart and product** (`core/decisions/04-who-and-when-to-grow.md`, `core/decisions/09-menu-and-product.md`): kitchen capacity, prep complexity, bottleneck-station time at peak.
- **Channels and delivery** (`core/decisions/10-channel-service-and-experience.md`; `core/guardrails.md`, "Their operation"): prep-time settings are a capacity control; menu markups are platform price markups; never invent prep steps or kitchen capacity.
- **Access by daypart** (`core/decisions/11-new-location-entry-and-cannibalization.md`): reach at lunch against dinner.
- **Competitive response** (`core/decisions/13-competitive-response.md`): the packaged-goods reaction study gives direction for promotions and advertising, not restaurants or new entry; rivals by occasion ("Who competes for the occasion").
- **Local reads** (`core/local-playbook.md`, sections 1, 2 and 5 and "What the ranking does and does not mean"; `core/regional-lens.md`): search sub-category plus town, e.g. "teriyaki [town]"; inspection records are the health department's, and a first inspection may mean a new owner.
- **Lighter spots** (`core/decisions/00-how-to-use.md`, "Lighter spots"): catering is covered more lightly.

## Measures here
The four funnel measures (`core/method.md`, section 2). The period is this plugin's choice; a brand reporting another period is read on it, named. Every Chosen or Repeated statement names act, period and base.
- **The act:** one visit or order, any channel or mode. **The period:** the past four weeks.
- **Known:** share of category buyers who know the brand, prompted or unprompted (say which).
- **Considered:** share who would consider it at their next visit or for a stated occasion; name wording and base.
- **Chosen:** share with at least one visit or order in the past four weeks.
- **Repeated:** visits or orders per buyer in those four weeks, from identified histories (coverage stated, preferred) or a recalled survey count (say so).
- Name a report's counted unit before reading Chosen or Repeated from it; sales totals don't place a brand in a stage.
- The consideration-to-usage gap points to Chosen but is not a conversion rate without a linked cohort and ordered windows (`core/guardrails.md`, "What people think").
- [inference] Four weeks: a year shows little movement, a week drops occasional buyers; each four-week period holds the same weekdays.

## Which decision family answers which question
Menu and basket: `core/decisions/09-menu-and-product.md`, family 9. Service and throughput (also 2 when sales are soft), ordering versus fulfillment: family 10. Pricing and value: 8. Unit portfolio and cannibalization: 11. Daypart expansion: 4. Franchise authority: family 2 and `core/method.md`, section 7. Creative and occasion: 4 and 6. Media incrementality: 5 and 7.

## Who competes for the occasion
Set by occasion, not menu type: a coffee shop, grocery prepared food and cooking at home can compete for the same weekday lunch. Build the set live (`core/local-playbook.md`).

## Format and segment

In the first substantive answer, state the working segment or format when inferred or materially ambiguous, so they can correct it; don't re-ask a segment they gave. Verify current competitors, prices, costs and openings live, never from a stored map or memory.

## Regional drivers that matter most for restaurants
- **Local prices and wages**: vary by metro, and so does value.
- **Income and household make-up**: the decision's geography; never average medians (`core/regional-lens.md`).
- **Food traditions**: which cuisines are familiar; never brand preference.
- **Climate, seasons and getting around**: hypotheses unless the brand's sales by month and channel or local data show them.
- **Local rules**: delivery-worker pay, beverage taxes, packaging rules.
- **Visitors and conventions; office attendance**: for destination units and weekday lunch, read published series live; a hypothesis until unit mix shows it.

## Diagnostic questions

- **Traffic or check:** "Fewer transactions, or the same number at a lower average check? Can your POS split that?"
- **Who's missing:** "Fewer new guests, or regulars coming less often?" Identifying loyalty or app data can split them; anonymous punch cards can't (`core/guardrails-evidence.md`, "Causes and timing").
- **Why they left / price room:** "Why did lapsed regulars stop? What did demand do around past price rises?"
- **Value against rivals:** "Do people near your stores see you as better or worse value than [the rivals you found]?"
- **The moment:** "Which moments, dayparts or channels moved?"
- **Other explanations:** before a value or awareness fix, name other causes (new rivals, staffing, speed, delivery fees) and what would tell them apart.

**Table service**, when the brand seats guests:
- **Parties, guests or spend:** "Fewer parties, smaller parties, or less spent per guest?" (Covers and reservation data may be unreliable.)
- **Booked or walk-in:** "Has booked demand moved differently from walk-ins; are you turning parties away?"
- **Drinks, pay model, visitors:** drink attach by daypart; how staff are paid (tips, service charge, inclusive prices); local against visitor share.

### Local industry data queries
NAICS 722511 (full-service), 722513 (limited-service) and 722515 (snack/nonalcoholic-beverage bars) are candidate code routes, not cuisine or price-tier definitions; verify version and coverage in the dataset; inspection data may lack NAICS. Census definition route: https://www.census.gov/naics/?details=722515&input=7225&year=2022 . For a state taxable-sales query, use the market file's “Where to look in this market” (when `modules.md` lists one): identical geography, period and tax basis; inspect suppression. A broad industry denominator can't show a narrow cuisine's share.

### Local checks for restaurants in any market
Only what could change the decision: workforce, tax, food-service and alcohol rules; access and capacity; verified substitutes; resident, worker, visitor and seasonal mix; actual delivery and reservation terms. Use official/local sources, not one market's rules as defaults; lookup dimensions, not a mandatory intake.

## Industry rules
- Menu nutrition or health claims need a reliable, substantiated basis under the applicable rules. For U.S. restaurant foods, FDA's rule (21 CFR 101.10, read at the eCFR) allows nutrient databases, cookbooks, analyses or other reasonable bases; a lab analysis is not the only route. Point to the official source; not legal advice.
- Verify the current food-claim rule at https://www.ecfr.gov/current/title-21/chapter-I/subchapter-B/part-101/section-101.10 . Requirements depend on the claim, operation and jurisdiction.
- For workforce, tips/service charges, tax, alcohol, accessibility or food-safety consequences, identify the jurisdiction and official regulator, then check coverage and effective date. This module supplies no legal rates or advice.
- Jurisdiction-specific requirements and tax treatment (tips, service charges, selling price) live in a built market's market file, not as national defaults; verify current applicability and use it for local source routes.

## Trade sources and their limits
Open the original; figures here aren't current. Each source describes its own sample, not the industry.
- Associations (National Restaurant Association, state); panels (Circana, Placer.ai, Technomic, Black Box Intelligence, NIQ, POS platforms); trade press (Nation's Restaurant News, QSR Magazine, FSR Magazine) for current developments.
- Newest-quarter company filings (e.g. Darden, Texas Roadhouse): claims under the company's own definitions. BLS food-away-from-home: the market CPI is not the operator's prices.
- **OpenTable:** online-reservation seated diners at participating restaurants; not walk-ins or no-show rates; not holiday- or weather-adjusted [R6].
- **Toast tips:** tipping-enabled merchants, card/digital tipped transactions; excludes cash and zero-tip; taxes/fees in the base [R7].
- **Franchised peers:** a franchise disclosure document's Item 19, via state registries, is the franchisor's own representation; not every franchisor makes one.
- Evidence to seek: official rule pages, filings, attributed press, local inspection, license and taxable-sales records, labeled review and search signals; subordinate to `core/local-playbook.md`, “Ranking sources”.

## Common traps
National chain results are not local demand; higher sales are not necessarily more people; higher checks are not necessarily higher prices; fewer items per order are not fewer visits. A menu trend is not this brand's customers' wish without evidence. Redemption, digital growth and member frequency don't show incrementality: say what a promotion is meant to buy and what it doesn't establish. Fit the plan to the operator's resources.

Across companies, also watch: different check denominators; off-premises traffic share read as sales share; patio space counted differently; a 53-week year against a 52-week one; one vendor's panel as the industry; a service charge read as a tip; old check-average bands instead of current disclosures.

## Source routes for admitted definitions
[R1] OpenTable, cover definition: https://www.opentable.co.uk/restaurant-solutions/resources/restaurant-cover-meaning/
[R2] Darden annual filing, check denominator and gift accounting: https://www.sec.gov/Archives/edgar/data/940944/000094094426000025/dri-20260531.htm
[R3] Cheesecake Factory annual filing, check wording and revenue: https://www.sec.gov/Archives/edgar/data/887596/000110465926018643/cake-20251230x10k.htm
[R4] Toast, guest-count capture: https://support.toasttab.com/en/article/Calculate-Guest-Count
[R5] eCornell, service cycle: https://s3.amazonaws.com/ecornell/content/SHA/SHA509/SHA509-video-transcript.pdf
[R6] OpenTable, industry methodology: https://www.opentable.com/c/state-of-industry/
[R7] Toast, tipping methodology: https://pos.toasttab.com/blog/data/restaurant-tipping-trends
[R11] Leenheer et al., loyalty self-selection: https://repub.eur.nl/pub/12168

## What this file leaves out
No maintained competitor roster, current prices, wage rates, market-share estimates, margin defaults, no-show norms, table-turn norms or vendor percentages. No other industry is built here. Historical examples are not runtime defaults.
