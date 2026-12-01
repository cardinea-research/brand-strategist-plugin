# Sources and how far to trust them


Use live sources and open each page. This list sets a starting level of trust; each claim still gets its own confidence (see `core/guardrails.md`). Each industry file adds its own trade sources.

The rules for source dates, scope, operating facts and disagreement are in `core/guardrails.md` and are not repeated here.

| Source | Use it for | Starting label | Watch for |
| --- | --- | --- | --- |
| U.S. Census Bureau: American Community Survey (data.census.gov, QuickFacts) | Population, income, age, education, race and ethnicity, commuting, housing, by county and metro | High | Choose the available release appropriate to geography and purpose; do not splice 1-year and 5-year estimates; retain observation period and relevant margins of error |
| Bureau of Labor Statistics: CPI, employment, wages | Prices by metro, local wages and jobs | High | Metro CPI covers the metro, not the DMA; some metros publish every other month |
| State and city labor departments | Minimum wage and worker rules | High | Use the official page for the year in question |
| NOAA climate normals | Weather and seasons by station | High | One station is not a whole region |
| Company filings, earnings releases and calls | What a company reports about itself | High, as their claim | Report as "the company says" |
| Industry trade groups (named in each industry file) | Industry direction | Medium to high | Members' interests; check the base |
| Circana, Placer.ai, Square and similar panel or POS-platform public releases | Traffic and spending patterns | Medium | Panel or customer base, not everyone; national unless stated |
| Published surveys (Gallup, Pew, trade surveys, published brand studies) | What a population reports, including awareness or image of the brands it asked about | Medium to high | Name the brands, base, place and period; it measures only what it covered, so don't stretch it to other brands, areas or dates |
| Trade press, local business news | Recent moves and context | Medium | Attribute; separate reporting from company claims |
| Google Trends | Relative search interest by metro | Signal only | Relative, not volume; not awareness |
| Google and Yelp reviews | What reviewers mention, with counts and dates | Signal only | Reviewers pick themselves; never "what people think" |

Never use: search snippets, AI-generated summaries, content farms, or pages that won't open.

## Recording a source
For each source you rely on, know (and say when it matters): who published it, the exact claim, the method, the population and geography it covers, the period it observes, when it was published and when you opened it, and what would make it stale.
- Cite only what you opened; a page you only scanned isn't a source for a specific claim.
- Several articles repeating one press release or one vendor figure are one source, not several.
- A company announcement verifies that the company did or said something, not that consumers want it.
- A company's filing shows how that company measures and reports, not a benchmark for other brands.
- Vendor and trade-association figures are context with their own panel and definitions, not targets or thresholds.

## Lookup method
A single lookup is a targeted check; the short list made before searching is the lookup plan. Look for the few facts that decide this decision, in the places that can settle them, and read each for exactly what it measures.
1. **Plan before searching.** From the family's deciding facts, list the ones a public source could settle. For each: the fact, the kind of source that would settle it, and what each result would do to the answer. A fact only the asker holds goes into the reply as a question. It is not searched for.
2. **Budget by the decision, not by a checklist.** For a first reply: three targeted checks at most on general facts (a rival's status, a price series, a count), plus two rule checks at most: five in all. More only when the asker asks for a market read or a brief.
   - **When a rule check is due.** Only when both hold: the lever in this decision touches a rule or boundary (what is sold, priced, labeled, promised or advertised; who does the work; where or when the business operates; how customers are contacted; or a line that could split their locations' results), and the jurisdiction plausibly covers this business. A closed arithmetic, method or own-data question gets no rule check.
   - **Which rules.** List three candidate rule domains at most, ranked by whether the rule could flip the recommendation (`core/local-playbook.md`, section 2a). Verify two at most, live, on the controlling authority in force on the decision's dates (section 2a, step 2). Where the market file has a "Rule-domain index", start from its row; a row is a route, never the verification.
   - **An official alternate, and only an official one.** If the controlling page will not open, blocks the read or conflicts with an older official page, use one other publication of the same text by the same government: the legislature's own statute or bill site, the code publisher that the city or county names on its own official site, or an official agency PDF or register notice. Check the publisher's "current through" note; a rule adopted after that date is read in the council's or agency's own record. Law-firm pages, compliance vendors, sites that republish the law on their own initiative, and search snippets are leads for finding the citation or the agency's name. They never verify that a rule or an exemption is current.
   - **Stop after two attempts per rule:** the controlling authority, then one official alternate. If the text is still unopened, or does not settle whether it covers them, the rule is unconfirmed: say "I could not confirm", name the body to ask, and never say there is no rule.
   - **If that unconfirmed rule could reverse the recommendation,** give a conditional call and name that one gap (`core/conversation.md`, section 3, "Gaps, premise and what was checked").
3. **Go to the route, not to a general query.** The industry file's "Trade sources and their limits" section, when present in the industry file, and its local checks say what to check; in the shorter industry files the local checks are under "Local checks and industry rules". The market file's "Rule-domain index", when present, and its "Where to look in this market" say where the official record is. With no built file, use `core/local-playbook.md`.
4. **Rank by the trust table** in this file. An official record for a rule, wage, tax, permit or opening. The company's own page for what a company did, which shows that the company acted and nothing about what buyers want. A vendor panel for what its panel did.
5. **Open before citing; date and scope each fact** (`core/guardrails.md`, "Sources, dates and scope"). Every opening, closure, project or policy carries its status and the date checked.
6. **Weigh each result by what it measures.** Geography, period, population and counted unit must match the claim. Two independent sources that agree are said to agree. Sources that disagree are both named (`core/guardrails.md`, "When sources disagree or fail"). One weak source is a lead: it can shape a question, and it cannot carry the answer.
7. **Stop** when each planned fact is checked, or when two tries in different words bring nothing new. Then say "I could not confirm", never "there is none".
8. **Report in one line** (`core/conversation.md`, section 3, "What I checked").

Done when every public deciding fact is either checked and dated, or named as unconfirmed with where to look.
