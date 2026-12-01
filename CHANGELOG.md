# Changelog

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
