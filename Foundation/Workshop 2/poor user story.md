h1. Upcoming Payment Schedule (Loans App)

*Priority:* High  
*Effort:* M

h2. User Story
* As a borrower
* I want to view my upcoming payment schedule
* So that I know when and how much I need to pay

h2. Acceptance Criteria

- Scenario: View upcoming payment schedule
  *Given* I am a logged-in borrower with a loan
  *When* I open the “Payment Schedule” screen for a selected loan
  *Then* I see my upcoming payments
  *And* each upcoming payment shows a due date and amount
  *And* the schedule is displayed in chronological order

- Scenario: Payment schedule reflects current loan state
  *Given* I am viewing the payment schedule for a loan
  *When* the loan details change (e.g., payment posted, interest updated, fees applied)
  *Then* the schedule updates to reflect the latest information

- Scenario: Schedule availability and errors
  *Given* I open the payment schedule
  *When* the schedule cannot be loaded
  *Then* I see an error message
  *And* I can try again


h2. Additional Notes
- The schedule may include “upcoming payments” for some period of time.
- The schedule should match what the borrower “needs to pay”.
- The schedule should work for different loan types.
- The screen should be consistent with other parts of the app