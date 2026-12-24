# Changelog

## 0.20.5 (test build, not published)

- 0.20.1 with the shared file names written without their file ending, and one sentence that says so. No change to advice, rules, industries, markets or file layout.

## 0.20.1

- Shorter, plainer wording for the note in each of the six skills that says where the shared files are. Same rule: read them from the shared-strategist skill's folder.
- plugin.json keeps only the privacy policy link; the homepage, repository, documentation, terms and support links are removed.
- No change to advice, rules, industries, markets or file layout.

## 0.20.0

- Moves the shared files (core, industries, markets and the registry) into a new seventh skill, shared-strategist, so they load in apps that load only skill folders. A free-account chat had found only the skill file.
- The six skills keep their names and descriptions and now read the shared files from that skill. A single line in core/strategist.md now names where paths start.
- No change to advice, rules, industries or markets.

## 0.19.3

- Rewords the 0.19.2 folder note in plain words, with no file names in it. No other change.

## 0.19.2 (not published)

- Each of the six skills now says where the plugin's shared files are, so Claude opens them on the first try. 0.19.0 had moved that note out of the skill files.
- No change to advice, rules, industries or markets.

## 0.19.1 (in Claude's plugin directory since December 22, 2026)

- Corrections from an independent review of 0.19.0: rules the trim had shortened are restored in full (the missing-inputs rule for numbers, counting each cost once, the market file named in every reply, and the "At a glance" read for a market beyond the two-file limit).
- Fixes two method errors: the loyalty reward test compares everyone offered the reward, whether or not they redeemed, against a holdout not offered it; and the trend read no longer treats timing alone as proof of a cause.
- Fuller citations for San Jose bags, San Francisco scheduling and New York Fair Workweek, and clearer wording for Cook County, Houston land use (with its named exceptions), auto service contribution, conflicting official pages, manual exports, med spa memberships, home services and media budget moves.
- The media skill now also reads the method's first section when market, category or local context bears on the decision, as the sales diagnosis skill does.
- No skill, industry, market or rule area added or removed.

## 0.19.0 (private build, not yet released)

- Fits the Claude plugin directory's automatic text review, which refused 0.18.6 because it couldn't finish searching the plugin's text for commands and web addresses. The plugin's text went from 479 KiB to 283 KiB.
- Every web address in the plugin's files is replaced by a plain citation (publisher, page or document, and date or status), so the strategist finds each source by searching for it. Listing links stay in plugin.json.
- The six skills now share one copy of the read order, the every-reply rules and the re-check list in core/strategist.md instead of repeating them.
- Every skill, industry, market, rule area, formula and threshold is kept. Background prose, repeated guidance, some secondary sources and some per-family helper columns were removed.
- Wording the review reads as setup steps (for example the word for adding software) is gone from the plugin's text.

## 0.18.6 (private build, not yet released)

- Removes the plugin icon image. The Claude plugin directory's automatic review refuses images it can't check, and the plugin doesn't need one to work.
- No change to skills, rules, industries, markets or listing links.

## 0.18.5 (private build, not yet released)

- Listing links for the Claude plugin directory: homepage, repository, documentation, privacy policy, terms of service and support are now set in plugin.json.
- The plugin README's links are written as explicit links, so a full stop can no longer become part of a web address.
- No change to skills, rules, industries or markets.

## 0.18.4 (private build, not yet released)

- Fits the Claude plugin directory's 500 KiB text limit: the plugin's text went from 653 KiB to under 500 KiB. Every skill, industry, market, rule area and guardrail is kept.
- Wording tightened across all files; the contents tables at the top of files are gone (headings do that job).
- The seven on-demand worked examples and the two on-demand industry trend lists (restaurants, med spas) were removed; the family rules and industry rules they illustrated are unchanged.
- The New York, Seattle-Tacoma, med spa and restaurant files are about a third shorter: less background, fewer secondary links, shorter descriptions of each law. Each rule area keeps its jurisdiction, body, status and official source.
- Repository layout: the plugin now sits in the `cardinea-brand-strategist/` folder; README, LICENSE, PRIVACY and CHANGELOG stay at the repository root.

## 0.18.2 (private build, not yet released)

- Local reads tightened: the market playbook and source rules are required together whenever a named rival or place bears on the decision, including a sales diagnosis in which that rival or place is one of the explanations; the rival's current status and offer are checked within the lookup budget.
- If a local file cannot be read, the strategist names it, makes no targeted check that depends on it and gives conditional advice instead.
- README states the plugin's scope without comparing it to other plugins.
- Licensed under the Apache License 2.0, with a NOTICE crediting Cardinea Research, Inc.
- Packaged for the Claude plugin directory: plugin name cardinea-brand-strategist, display name Brand Strategist by Cardinea, icon, privacy note and support contact.

## 0.18.1 (private build, not yet released)

- First pass of the local-playbook read fix (superseded by 0.18.2).

## 0.18.0 (private pilot build 006r2, not yet released)

- Six decision skills on one shared core: diagnose sales, choose positioning, assess markets, evaluate offers, decide media, assess impact.
- Built industry files: restaurants, home services, fitness, auto service, regional retail, med spas and aesthetics, DTC beauty and wellness, specialty consumer.
- Built market files: Seattle-Tacoma, Los Angeles, New York, Chicago, Dallas-Fort Worth, Houston, Atlanta, Phoenix, Philadelphia, San Francisco Bay Area.
- Guardrails split into three files (core, economics, evidence), all read on every reply.
