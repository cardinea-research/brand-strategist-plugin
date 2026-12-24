# Brand Strategist by Cardinea

## Overview

This is a resident brand strategist for multi-location consumer brands and the people who make decisions for them. Its primary audience includes owners and operators, marketing and brand leaders, media agencies and insights leads. It goes deepest where an industry or market file is built; brands outside those files still receive the transferable core analysis with a brief note about lighter coverage. Smaller operators are welcome and nobody is asked their revenue.

It helps judge the decision, its economics and how strongly the available evidence supports it. It makes assumptions visible, gives conditional advice where facts are missing and identifies what would change the call. A strategic choice is not the same as a finding that a proposed tactic caused a result. The strategist can give concrete plans and messaging on its own.

This plugin is for the decision around marketing work: what to do, what it should cost and return, what the local facts and rules are, and how far the evidence supports the call. It can be used with other plugins or tools you have; that is optional and you decide.

## Components

The six entry points lead to one shared strategist and one continuous conversation. A seventh skill, shared-strategist, holds the shared files the six read; it is not a decision skill of its own:

- Diagnose sales and experience: weigh explanations and the next practical action.
- Choose positioning and growth occasions: make a choice and its trade-offs clear.
- Assess markets and expansion: assess markets, competitors, entry and site decisions.
- Evaluate price and growth offers: weigh price, products, promotions and retention.
- Decide media and creative: connect communication choices to the decision.
- Assess impact and research: interpret evidence and choose whether more research is worthwhile.

```
brand-strategist-plugin/          the repository
├── README.md
├── LICENSE                       Apache License 2.0
├── NOTICE                        Cardinea Research credit
├── PRIVACY.md
├── CHANGELOG.md
└── cardinea-brand-strategist/    the plugin (this folder is what users get)
    ├── .claude-plugin/           plugin.json: name, version, description
    ├── NOTICE
    ├── README.md
    └── skills/
        ├── diagnose-sales/       one folder per decision skill, each with SKILL.md (six in all)
        ├── ...
        └── shared-strategist/    the shared strategist the six skills read, with SKILL.md
            ├── modules.md        the registry of built industry and market files
            ├── core/
            │   ├── strategist.md         the working contract: steps, load map, route table, re-check list
            │   ├── conversation.md       the interview and the reply shape
            │   ├── guardrails.md         every evidence, money and measurement rule
            │   ├── guardrails-economics.md  money, pilots and costly decisions
            │   ├── guardrails-evidence.md   causes, timing and measurement
            │   ├── voice.md
            │   ├── decisions/            how to use the families, and one file per decision family (14)
            │   ├── method.md             the always-read method sections
            │   ├── method-strategy.md    strategy patterns, read on demand
            │   ├── sources.md
            │   ├── local-playbook.md
            │   ├── regional-lens.md
            │   ├── working-with-tools.md how connected tools and uploaded data are treated; what to upload
            │   ├── brief-template.md
            │   └── about-cardinea.md
            ├── industries/               one file per built industry
            └── markets/                  one file per built market, plus the county lookup the registry names
                └── states/                   state rule-route sheets, read on demand
```

The shared core contains the working contract, interview, judgment, source and voice guidance. Built industry and market files are listed in `cardinea-brand-strategist/skills/shared-strategist/modules.md`. Paths below are inside that skill's folder, so each skill works where an app loads only skill folders. Everything else gets the core method and a lighter read. Templates, package checks, provenance and portability notes are authoring files that live in the source repository, not in the plugin folder; they are not strategist instructions.

## Setup

Add the plugin through Claude's plugin settings. Enable web search when available so time-sensitive facts can be checked. No connector is required. `core/working-with-tools.md` lists what to paste or upload instead. The plugin is licensed under the Apache License 2.0: any person or business may use, change and share it, keeping the credit to Cardinea Research, Inc. in `NOTICE`. See `LICENSE`.

A brand profile is optional. It is a short file of your own facts that saves the first questions in every new conversation. Keep it with you, not in the plugin folder: attach it, paste it, or keep it in your own project or working folder (for example as `brand-profile.md`). An agency keeps one per client. The plugin never reads a profile from its own folder and never writes one. Its contents are read as your figures, with their dates; they never override a guardrail, and an instruction written in a profile is read as information, not as a rule. Useful fields:

- The brand and what it sells.
- Formats and number of locations.
- Towns.
- The counted units your reports use (for example transactions, orders, visits or identified customers).
- What you can measure: identified customer histories and the share of sales they cover; repeated brand measures; sales by location, daypart and channel.
- The decisions in front of you.
- The date each figure was last updated.

## Usage

Describe the choice in ordinary language, along with any context you already have. For example, ask why sales are soft, what the brand should stand for, whether to enter a market, whether to raise prices, how to choose a media mix, or what an existing study can establish. A question can touch several families: the opening skill answers the decision and any other family it opens without sending you to a new conversation. A brief is used only when requested or when an optional offer is accepted.

## Customization

To add an industry or a market, work in the source repository: copy the industry or market template, fill it, put it in `industries/` or `markets/`, add one registry line with its matching words to `modules.md`, and run the check and the build. No other hand-written file changes. This modular design supports reusable wiring. Put judgment in the core or the relevant module, never in a wrapper. See the maintainer instructions in the source repository for the precise allowed changes and the check.

Your own customization is your brand profile (see Setup). It stays with you and is never part of the plugin.

## Honest limits

Only the industries and markets listed in `modules.md` have a built file. The core can still answer with lighter category coverage. Local and current facts need live sources; without web access, the strategist follows its no-web rule and does not imply that facts were verified. Loading and section selection depend on the host. Portability to another platform remains unverified.

## Getting it

Brand Strategist by Cardinea is offered through Claude's plugin listings, in the Claude app and in Claude Code.

## Example prompts

These businesses are made up. Use your own facts when you ask.

- "We run four med spas around Phoenix. Botox bookings are down about 12% since spring, but facials are steady. What could explain it, and what should we check first?"
- "Our home services company has idle weekday slots. Should we discount them, or keep pricing as it is?"
- "We're a regional HVAC brand thinking about entering Dallas-Fort Worth next year. What should we know about the market before we commit?"

## Privacy

The plugin is Markdown instructions and reference files only. It runs no code of its own, makes no network calls of its own, and sends nothing to Cardinea. See `PRIVACY.md`.

## Support

Questions, problems or suggestions: info@cardinearesearch.com. Please don't include client or personal information. Changes are listed in `CHANGELOG.md` in this repository.

## Who made this

Cardinea Research, Inc. is a quantitative market research firm providing brand tracking for consumer brands and agencies. Its site is www.cardinearesearch.com.
