# Financial Analytics for Better Execution Decisions

## Business Question

How can a finance team use foreign exchange quotes to compare available pricing and decide which transactions merit a closer review?

## Business Context

A financial report needed a clearer way to compare pricing. The quoted bid–ask spread is the gap between the two prices shown at a point in time. Evaluating actual execution costs requires the trade’s fill price, an appropriate benchmark, and any applicable fees. Demonstrating realized savings would also require a measured baseline and comparable results.

## My Contribution

I developed and validated spread calculations across transaction types, investigated exceptions, and presented methodology choices to business reviewers. I helped integrate the analysis into an existing report and checked the effect of the changes on views users already relied on.

## Approach and Key Decisions

I examined individual transactions before interpreting aggregates. I explained how treating an incomplete or unusual quote as eligible, excluded, or flagged could change both the benchmark and what the summary represented. That gave reviewers a basis for choosing rules they could explain and apply consistently.

Before changing the report, I used AI assistance to organize questions about which calculations and report views might be affected and to draft targeted checks. I defined what needed checking, ran selected checks in the reporting tool, and reviewed the results. Reproducing a calculation with the same inputs supports internal consistency. Some cases still required independent financial validation against source evidence.

## Validation and Outcome

The checks compared calculations with underlying records and examined existing report behavior. This work helped identify results suitable for review and exceptions that needed further investigation. Final business acceptance, routine adoption, and realized financial savings remained unverified.

## Transferable Business Capabilities

This approach supports financial decision-making and consultative solution design. I translate a business question into a measure, explain how alternative rules affect its interpretation, and identify the evidence reviewers need before relying on it.

## Illustrative Example

**Fictional scenario with synthetic quotes.** A finance team compares three indicative quotes for the same currency pair at the same time. It subtracts the bid from the ask and flags any quote missing either side.

| Provider | Bid | Ask | Quoted spread | Review status |
| --- | --- | --- | --- | --- |
| Alpha | 1.1020 | 1.1024 | 0.0004 | Comparable |
| Bravo | 1.1019 | 1.1027 | 0.0008 | Comparable |
| Charlie | 1.1021 | Missing | Unavailable | Incomplete quote |

Alpha has the narrower spread among complete quotes in this snapshot. The comparison can guide follow-up. Assessing execution quality would require actual fills, timestamps, trade sizes, applicable fees, and a benchmark for comparable trades.

[Back to the portfolio](../README.md)
