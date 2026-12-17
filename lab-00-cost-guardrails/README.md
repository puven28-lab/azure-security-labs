# Lab 0: Cost Guardrails

## Scenario
A small team is starting azure labs on a limited budget. 
Before deploying we need early warning on the spending within our planned budget

## What I built
- Name: budget-sub-labs-monthly
- Scope: Azure subscription
- Amount: 10.00 USD, resets monthly
- Alerts: Actual cost at 50% and 80%, Forecasted cost at 100%
- Alert recipient: personal email

## Security decisions
1. Budget is not more than $10 Monthly, so any spending above that means
something was left running.
2. Forecasted 100% to ensure the we get the alert before it reached $10. 
3. A budget only alerts and does not stop spending.
The real control is deleting resource group after each lab.

## Validation

![Budget created - $10 monthly](01-budget-list.png)
![Budget created - $10 monthly](02-subscription-budgets.png)

## Cleanup and cost
- Cost: $0.00
- Nothing to delete. The budget is free and stays active for all labs.

## Lessons learned
1. Creating the alerts failed with:
   "Action group or at least one email address is required for all budget threshold (% OF BUDGET)."
Fix: added my email under Alert recipients (email). Without a recipient, a budget alert reaches nobody.

![Missing email error](03-email-error.png)
