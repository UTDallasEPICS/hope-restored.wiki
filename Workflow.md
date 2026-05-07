# Workflow-Staff-Login-and-Session
### Who this is for: Staff/Admin users of the private admin app
**Goal: Sign in and access protected admin pages**

Pages involved

/login
/Home
Protected pages: /inventory, /checkout, /reports, /activity
Workflow

User opens /login.
User toggles login/sign-up flow and completes OTP/email auth.
Middleware checks session on protected routes.
If unauthenticated, user is redirected back to /login.
Notes

Session check is enforced on route middleware.
Login is currently the primary entry point into protected workflows.

# Workflow-Inventory-Intake
### Who this is for: Staff/Admin
**Goal: Add donated inventory into stock**

Pages involved

/inventory
Workflow

User selects a category (e.g., Shirts, Shoes, Blankets, Other Items).
For size-based categories, user enters quantities by section:
Mens
Womens
Children
User clicks Confirm Addition.
A confirmation popup shows exactly what will be added.
User confirms; records are written and inventory view refreshes.
Notes

Empty size input fields are interpreted as “no addition for this size.”
Simple categories (e.g., snack packs/hygiene packs/blankets) use single quantity flows.

# Workflow-Checkout-Item-Removal
### Who this is for: Staff/Admin
**Goal: Remove inventory when items are distributed**

Pages involved

/checkout
(optional follow-up) /inventory
Workflow

User fills recipient context (name/date) and removal quantities.
User chooses size/gender where relevant.
System validates availability.
User confirms in checkout modal.
Removal is posted and reflected in inventory/reporting data.

# Workflow-Reporting
### Who this is for: Staff/Admin
**Goal: View current and historical inventory movement**

Pages involved

/reports
Workflow

User opens report view for current data.
User can open daily/weekly/monthly report pickers.
User selects a period and views aggregate or detail report.
User can drill into category size/gender detail rows.

# Workflow-Activity-Audit
### Who this is for: Staff/Admin
**Goal: Audit recent changes to inventory/resources/reports actions**

Pages involved

/activity
Workflow

User opens activity page.
Filters by action type/search/row count.
Reviews entries with actor, summary, and details.
Uses as operational audit trail for system changes.
