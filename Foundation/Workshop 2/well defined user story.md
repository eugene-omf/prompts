h1. Bi-Weekly Autopay Setup and Schedule Preview

*Priority:* High
*Effort:* L

h2. User Story
* As a borrower
* I want to set up bi-weekly autopay, select my preferred start date, choose between Budget Match or Fast Track, and preview a 12-month payment schedule including weekend/holiday adjustments
* So that I can plan and understand my payments

h2. Acceptance Criteria

- Scenario: Select bi-weekly start date or payday anchor
  *Given* I am on the Autopay setup screen and my loan is eligible for autopay
  *When* I select "Bi-Weekly" and choose a start date or the "Next payday" anchor
  *Then* my selection is validated
  *And* the selection is saved
  *And* the selection is displayed in the setup summary

- Scenario: Choose Budget Match or Fast Track mode
  *Given* I have selected the Bi-Weekly cadence
  *When* I choose either "Budget Match" or "Fast Track" mode
  *Then* the chosen mode is persisted
  *And* it is used to generate the schedule amounts

- Scenario: Preview 12-month schedule with adjustments
  *Given* cadence and mode are selected
  *When* I open the schedule preview
  *Then* I see the next 12 months of payment dates and amounts
  *And* months with three bi-weekly dates are indicated
  *And* payments falling on weekends/holidays are adjusted to the next business day and clearly labeled as adjusted

- Scenario: Fast Track shows payoff and savings estimates
  *Given* I have selected Fast Track mode
  *When* I view the schedule preview
  *Then* I see an estimated payoff date
  *And* I see estimated interest savings based on the selected start date and schedule
  *And* I see a disclosure that estimates may vary with timing and balance changes

- Scenario: Differentiate bi-weekly versus semi-monthly
  *Given* I am reviewing cadence options
  *When* I view the explanatory messaging and tooltips
  *Then* bi-weekly (every 14 days) is clearly differentiated from semi-monthly (two fixed dates per month)
  *And* the impact on dates and total yearly payments is explained

- Scenario: Persist configuration after confirmation
  *Given* I have completed reviewing my selections
  *When* I confirm my selections
  *Then* the autopay configuration (cadence, start date/payday anchor, and mode) is persisted
  *And* it is visible on the Autopay screen and reflected in the payment schedule

h2. Dependencies
* Recurring payments service to store autopay configuration and schedule metadata
* Loan ledger/servicing system for principal vs due application and payoff projection inputs
* ACH/payment processor integration (existing) for eligibility and account linking
* Business-day/holiday calendar service to calculate adjustments
* Time-zone service to render dates/times accurately in local time
* Mobile/web UI updates for setup flow, preview, and messaging

h2. Technical Notes
* Implement bi-weekly cadence generation (every 14 days) starting from the selected anchor (explicit start date or "Next payday").
* Business-day adjustment: shift payments falling on weekends or recognized holidays to the next business day; reflect these adjustments in the preview without marking them late.
* Budget Match: schedule two half-payments per monthly obligation; if a calendar month contains a third bi-weekly date, indicate it in the preview but do not schedule a payment on that date.
* Fast Track: schedule continuous 14-day payments (26 half-payments/year); extra cycles beyond monthly obligation apply to principal per servicing rules.
* Compute and display estimated payoff date and interest savings for Fast Track using a standard amortization estimate (daily accrual); include disclosure that estimates vary by timing and balance changes.
* Create a schedule preview service endpoint that returns the next 12 months of dates, amounts, and business-day adjustments; ensure idempotent generation and time-zone awareness.
* Persist user selections (cadence, start date/payday anchor, mode) in the recurring payments configuration; expose a read API to render the setup summary and preview.
* Accessibility: ensure clear copy, tooltips, and labels differentiating bi-weekly vs semi-monthly; support localization.
* Telemetry: track selection of cadence/mode, preview opens, setup completion, and errors to inform future iterations.

h2. Non-Functional Requirements
* Idempotent schedule generation with consistent results for the same inputs.
* Time-zone aware computations and rendering in the user's local time.
* Accessibility compliance (WCAG 2.1 AA) and localization support.
* Observability: logs and metrics for schedule generation latency, errors, and cost where applicable.
* Clear disclosures for estimates; no PII leakage in logs/telemetry.

h2. Assumptions and Preconditions
* The borrower is eligible for autopay and has a linked payment account.
* Holiday calendar service is available for the relevant region(s).
* Servicing rules define the application of extra cycles to principal.
* Autopay execution engine already exists; this story covers setup and preview only.

h2. INVEST Assessment
* *Independent:* Yes – setup and preview are scoped independently of payment execution.
* *Negotiable:* Yes – copy and preview details are adjustable.
* *Valuable:* Yes – provides planning clarity for borrowers.
* *Estimable:* Yes – bounded scope with defined inputs/outputs.
* *Small:* Yes – targeted as a single-sprint deliverable.
* *Testable:* Yes – acceptance criteria define observable inputs/outputs and accuracy validation.