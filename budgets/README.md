# Budgets

Manage one company-wide operating budget for each fiscal year. Compare a selected
month and fiscal year to date with SPRK’s posted Income Statement amounts, then
download the full comparison as CSV.

## Add accounts directly

1. Open **Budget Plans** and choose **Add accounts**.
2. Enter the first day of the fiscal year's first month and continue to review.
3. Review the active income and expense posting accounts that are missing from
   this fiscal year's plan. Use the row numbers to select or deselect accounts,
   then choose **Calculate selected** to save the selection.
4. Edit the new rows in **Budget Plans** to enter the monthly amounts. The new
   rows start with blank months. Enter zero when a month has an explicit zero
   budget.

Add accounts checks up to 200 Chart of Accounts entries per run. Use **Import
budget** for accounts outside that list. Rows already in the selected plan are
excluded from the review. To fill or change amounts on an existing row,
including a row added here, edit it in **Budget Plans**.

## Import your budget

1. Open **Budget Plans** and choose **Import budget**.
2. Enter the first day of the fiscal year’s first month, then upload a CSV or
   Excel file. Use the workflow’s download or the [example worksheet](templates/annual-budget.csv).
3. Enter an active income or expense posting account code on each row. Keep
   leading-zero codes as text. **Month 1** is the fiscal year’s first month. For
   a July fiscal year, Month 1 means July.
4. Enter an amount in at least one month. Leave unplanned months blank and use
   zero for an explicit zero budget. Enter revenue and expense amounts with the
   same normal-side signs you use on the Income Statement.
5. Review the matches and amounts before saving. The import supports up to 500
   accounts. If an account already has a row for the same fiscal year, edit its
   monthly amounts on **Budget Plans**. An identical import can be repeated
   safely.

## Review the comparison

In **Reports**, open **Budget vs Actual**, choose the plan start and reporting
month, then run the report. The comparison shows the selected full month and
year to date through its last day, in the company’s base currency. **Variance**
shows whether the result is favorable. Higher revenue and lower expenses are
positive. A missing budget appears blank, including on accounts with actuals
and no budget. Year-to-date budget totals use the amounts entered through the
selected month.

Use **Export CSV** to download all account rows and the period context. The
export uses the same ledger and plan as the on-screen comparison. Refresh the
report if balances or budget amounts have changed since it ran.
