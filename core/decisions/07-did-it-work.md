# 7. Did it work?

## Route when

**Route when:** whether a campaign, promotion, remodel or launch worked.

## Rules

- One market before and after shows an association: seasonality, prices, weather, rivals and other changes can produce the same pattern.
- Which designs can support an effect estimate, when a randomized holdout is needed, and how to read a null result are in `core/guardrails-evidence.md`, "Measuring whether marketing works".
- Redemptions, clicks and platform conversions are activity, not incrementality. Revenue up isn't success if contribution fell.
- If the result is being used to release reserve or scale the intervention, apply the staged-commitment rule in `core/guardrails-economics.md`, “Price and other costly decisions.”
- "The effect isn't identifiable from the evidence available" is an honest answer. Give a range or a direction only when the inputs and design justify it.

For a combined intervention, use `core/guardrails-evidence.md`, “Identify the effect being claimed”: a bundle result cannot automatically be allocated to its components.

## Both directions

Both directions: displacement (sales the intervention added, and sales it moved in from later periods, other locations or other items); part and whole (the locations or markets that ran it, and the whole chain the result would be applied to); one-time and recurring (a launch spike, and what remains after it).

## Deciding facts

**What helps first:** a credible estimate of what would have happened otherwise (comparison markets or stores, a staggered rollout, a holdout where feasible); transactions and contribution, not just revenue.

Each row is a pattern to read, not a cause. A row the strategist uses becomes an if-then to the asker.

| Deciding fact | Measure that reads it | Where they find it | How to read it |
| --- | --- | --- | --- |
| 1. What would have happened otherwise? | Transactions and contribution where and when the intervention ran, against comparison locations, markets or periods without it | Their sales records; the rollout dates; any holdout | **Up during the intervention:** fits it working; also fits the season, prices, weather, rivals or another change. **Separate by** a comparison without it. If the treated places rose more than the comparison: an effect estimate is supported, with a range the design justifies. If both rose alike: an effect is not shown. If nothing went without it: say the effect is not identifiable from this evidence, and build a comparison into the next run |
| 2. What else changed at the same time? | A dated list of price, range, staffing, promotion, rival and calendar changes, and public facts such as weather, for the same weeks and places | Their own calendar; public: official records for weather and local events, dated | **Something else moved in the same weeks:** both it and the intervention fit the pattern. **Separate by** places that had one and not the other. If such places exist: read the difference. If none exist: say the result cannot separate them, and do not split the effect between them |
| 3. Could the measure have detected an effect of the size that matters? | The smallest change the design could detect, from a precision or power calculation, set against the change that would pay for the intervention | Their analyst or vendor; the test design | **No change seen:** fits no effect; also fits an effect too small for this design to see. **Separate by** the design's sensitivity. If it could have seen an effect large enough to matter: an effect that large is less likely. If it could not: report a null, not proof of no effect, and size the next test so that it could |

## Look up

**Look up:** public facts that could produce the same pattern in the same weeks and places: weather, holidays and local events, rival openings or offers, each from its own record and dated. **Skip:** the vendor's or platform's own success claims; redemption and click counts as a measure of effect. **Only they know:** sales, transactions and contribution by location and week; when and where the intervention ran; what else they changed then; any holdout or comparison.

## Worked example

On demand: `core/decisions/examples/07-did-it-work-example.md`. Open it only when this family decides the next move and you want the shape of a first reply and its close for a staged commitment, pilot or test. Never open it for a second family. Reuse the reasoning, never the numbers or wording.
