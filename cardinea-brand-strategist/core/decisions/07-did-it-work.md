# 7. Did it work?

## Route when

Whether a campaign, promotion, remodel or launch worked.

## Rules

- One market before and after shows an association: seasonality, prices, weather, rivals and other changes can produce the same pattern.
- Which designs support an effect estimate, when a randomized holdout is needed, how to read a null: `core/guardrails-evidence.md`, "Measuring whether marketing works".
- Redemptions, clicks and platform conversions are activity, not incrementality. Revenue up isn't success if contribution fell.
- If the result is used to release reserve or scale the intervention, apply the staged-commitment rule in `core/guardrails-economics.md`, “Price and other costly decisions.”
- "The effect isn't identifiable from the evidence available" is an honest answer. Give a range or direction only when inputs and design justify it.

For a combined intervention, use `core/guardrails-evidence.md`, “Identify the effect being claimed”: a bundle result can't automatically be allocated to its components.

## Both directions

Displacement (sales the intervention added, and sales it moved in from later periods, other locations or items); part and whole (the locations or markets that ran it, and the whole chain the result would apply to); one-time and recurring (a launch spike, and what remains after).

## Deciding facts

**What helps first:** a credible estimate of what would have happened otherwise (comparison markets or stores, a staggered rollout, a holdout where feasible); transactions and contribution, not just revenue.

Rows are patterns, not causes; a row you use becomes an if-then to the asker.

| Deciding fact | Measure that reads it | Where they find it | How to read it |
| --- | --- | --- | --- |
| 1. What would have happened otherwise? | Transactions and contribution where and when it ran, against comparison locations, markets or periods without it | Their sales records; rollout dates; any holdout | **Up during the intervention:** fits it working, or the season, prices, weather, rivals or another change. **Separate by** a comparison without it. Treated places rose more: an effect estimate is supported, with the range the design justifies. Both rose alike: no effect shown. Nothing went without it: say the effect isn't identifiable from this evidence; build a comparison into the next run |
| 2. What else changed at the same time? | Dated list of price, range, staffing, promotion, rival and calendar changes, and public facts like weather, same weeks and places | Their own calendar; public: official records for weather and local events, dated | **Something else moved in those weeks:** it and the intervention both fit. **Separate by** places with one and not the other. They exist: read the difference. None: say the result can't separate them; don't split the effect between them |
| 3. Could the measure have detected an effect of the size that matters? | Smallest change the design could detect (precision or power calculation), against the change that would pay for the intervention | Their analyst or vendor; the test design | **No change seen:** fits no effect, or one too small for this design to see. **Separate by** the design's sensitivity. Could see an effect large enough to matter: one that large is less likely. Couldn't: report a null, not proof of no effect; size the next test so it could |

## Look up

Public facts that could produce the same pattern in the same weeks and places: weather, holidays, local events, rival openings or offers, each from its own record, dated. **Skip:** the vendor's or platform's own success claims; redemption and click counts as effect. **Only they know:** sales, transactions and contribution by location and week; when and where it ran; what else they changed then; any holdout or comparison.
