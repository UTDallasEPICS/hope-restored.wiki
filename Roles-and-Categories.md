# User Roles and Permissions
### Public User
* Can access the public web component pages.
* Can browse high-level resource information.

### Authenticated Staff
* Intended to perform day-to-day inventory operations:
* Add inventory
* Checkout/remove inventory
* View reports
* View activity

### Authenticated Admin
* Intended to perform staff actions plus admin-only operations (e.g., amend endpoints).

### Important current-state note
* The schema supports staff and admin roles.
* Session enforcement is active.
* Fine-grained role denial logic exists conceptually but appears currently not enforced in requireSession (role-check block is commented), so this should be documented as “planned/partial” until re-enabled.
