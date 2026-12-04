# Changelog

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
- Packaged for the Claude plugin directory: install name cardinea-brand-strategist, display name Brand Strategist by Cardinea, icon, privacy note and support contact.

## 0.18.1 (private build, not yet released)

- First pass of the local-playbook read fix (superseded by 0.18.2).

## 0.18.0 (private pilot build 006r2, not yet released)

- Six decision skills on one shared core: diagnose sales, choose positioning, assess markets, evaluate offers, decide media, assess impact.
- Built industry files: restaurants, home services, fitness, auto service, regional retail, med spas and aesthetics, DTC beauty and wellness, specialty consumer.
- Built market files: Seattle-Tacoma, Los Angeles, New York, Chicago, Dallas-Fort Worth, Houston, Atlanta, Phoenix, Philadelphia, San Francisco Bay Area.
- Guardrails split into three files (core, economics, evidence), all read on every reply.
