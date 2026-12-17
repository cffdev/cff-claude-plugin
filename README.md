# Cash Flow Frog for Claude

Connect Claude to [Cash Flow Frog](https://cashflowfrog.com) for intelligent cash flow analysis, AR/AP management, scenario planning, and financial reporting — grounded in live data from your connected accounting platform.

Custom report exports, Excel report templates and loan-agreement reading use a second AI model: Anthropic's Claude, run by Cash Flow Frog on Amazon Bedrock (AWS). See [AI Models Used by Cash Flow Frog](#ai-models-used-by-cash-flow-frog).

## Prerequisites

- An active Cash Flow Frog account ([sign up at accounts.cashflowfrog.com/signup](https://accounts.cashflowfrog.com/signup))
- At least one company configured with a connected accounting integration (Xero, QuickBooks Online, QuickBooks Desktop, Sage Intacct, Odoo, Zoho Books, FreshBooks, or Plaid)

## What You Can Do

**Visibility & Forecasting**
- Get your current cash position with 30/60/90-day projections and runway
- Run cash flow forecasts over any date range with daily, weekly, monthly, or quarterly groupings
- Detect periods where your projected balance goes negative before they happen
- View all bank account balances

**AR & AP Management**
- Review outstanding invoices, bills, estimates, sales orders, and purchase orders
- Set or reschedule expected collection and payment dates to fine-tune your forecast
- Split large transactions across multiple installment dates
- Bulk-reschedule payments for cash conservation strategies

**Scenario Planning**
- Create "what if" scenarios (new hire, new lease, expansion plan)
- Add one-off or recurring income and expense projections
- Compare up to 5 scenarios side by side over any period

**Debt**
- See all loans and lines of credit with balances, rates, payment schedules, and upcoming maturities
- Review and confirm loan terms found in your books, or read them from a loan agreement you upload in the Cash Flow Frog app
- Model what-if borrowing, extra payments, and draws in a scenario before making them real

**Analysis & Reporting**
- Break down cash flow by category, customer/vendor, project, department, or class
- Compare actuals vs. planned amounts by category (budget vs. actual)
- Generate PDF cash flow reports with charts and bar graphs
- Export custom AI-built reports as Excel or CSV files

## Getting Started

Once installed, ask Claude anything about your cash flow:

> "What's my current cash position and runway?"
> "Show me my cash flow forecast for the next quarter"
> "Which invoices are overdue and by how much?"
> "Create a scenario where I add two salespeople starting next month"
> "Compare my base scenario vs the expansion plan for Q1"
> "Generate a PDF cash flow report with category breakdown"

Claude handles multi-step workflows automatically and will ask for clarification when needed.

## Notes

- **Data freshness:** Data is synced from your connected accounting software. If your forecast looks stale, ask Claude to check your accounting connection; it will give you a link to reconnect if needed.
- **Account categories:** Cash flow categories ("Account Types") control how accounts are grouped in reports. Ask Claude to review or update your account mappings if categories look incorrect.
- **Scenarios:** Every forecast runs against a scenario. Your main scenario is the one marked as active. New scenarios let you model changes without affecting your base forecast.
- **Changes:** Claude asks before deleting anything or making a change that can't be undone.

## AI Models Used by Cash Flow Frog

Three features pass your request or file to a second AI model, which writes the result. That model is **Anthropic's Claude, run by Cash Flow Frog on Amazon Bedrock (Amazon Web Services)** in Cash Flow Frog's own AWS account.

- **Custom report exports:** your saved report layout and the report's cash flow data go to the model, which writes the Excel or CSV file you download.
- **Excel report templates:** a template you attach to a custom report goes to the model, which reads its layout.
- **Reading loan agreements:** a loan agreement you upload goes to the model, which reads the loan terms from it. Agreements are processed in US regions. Nothing is read until you consent in the Cash Flow Frog app.

Every other tool returns data from Cash Flow Frog directly, with no second model involved.

## Privacy

Cash Flow Frog receives only the inputs of the tools Claude calls, such as a date range or a scenario name. The plugin does not send your conversation, its history, or a summary of it to Cash Flow Frog. See the [privacy policy](https://cashflowfrog.com/privacy-policy).

## Support

[help.cashflowfrog.com](https://help.cashflowfrog.com)
