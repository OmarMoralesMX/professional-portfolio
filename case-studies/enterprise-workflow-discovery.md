# Enterprise Workflow Discovery & Requirements Validation

## Business Question

What does a team need to learn about an established workflow before committing to a replacement?

## Business Context

An existing requirements draft described a proposed replacement for a workflow that spanned multiple roles and operating regions. Several decisions still needed clarification, including who could approve requests, when a request was complete, and which exceptions warranted a different process. Leaving those questions open made it harder to judge feasibility, estimate implementation effort, and define what users would need to verify.

## My Contribution

I reviewed the existing draft, traced the documented process, and compared it with the proposed workflow. I turned gaps and conflicting descriptions into questions that stakeholders could answer. I organized the questions by workflow and focused attention on decisions that affected scope, controls, or what users would accept.

## Approach and Key Decisions

For each material uncertainty, I identified the process step affected, the role that could confirm it, and the evidence needed to resolve it. This made it easier to distinguish a design choice the project team could evaluate from a decision that needed a business owner.

One question was what it means to complete a request. If approval only authorizes the work, closing the request at that point can obscure whether the work actually happened. Clarifying both events helps the team decide what the system must capture, how handoffs should work, and which controls are feasible before making a delivery commitment.

## Validation and Outcome

I organized the open questions by their consequences for the workflow and identified what evidence would support a decision. The work established a basis for discussing acceptance criteria with stakeholders. The proposed rules still needed confirmation from the responsible teams.

## Transferable Business Capabilities

The same approach is useful in customer-facing discovery. Ask how the customer works today, where delays or control gaps matter, and which exceptions could change scope or cost. Bringing those questions to the people who own the process helps both sides assess feasibility and agree on what a successful implementation should demonstrate.

## Illustrative Example

**Fictional scenario.** A facilities team wants a portal for maintenance requests. One site considers a request complete when a supervisor approves it. Another closes it after a technician records the repair.

Ask both sites what each event should trigger. Then test whether separate statuses let supervisors schedule approved repairs and requesters see when the work is complete.

```text
Request submitted → Supervisor approves → Repair recorded
                          ↓                       ↓
                   Ready to schedule         Work complete
```

[Back to the portfolio](../README.md)
