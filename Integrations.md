# Integrations Overview
## This project integrates with third-party libraries/services for:

* Authentication
* Email delivery for OTP
* Database access
* UI iconography
* Search primitives (resource search path)
Each integration has a dedicated page explaining what is used, how it is used, and why.

## Integration-Better-Auth
### Better Auth

What is used
* Better Auth server configuration for sessions and credentials
* Better Auth Vue client plugin for frontend auth state
* Email OTP plugin flow

How it is used
* Server auth is configured in admin auth library.
* Client calls auth APIs and session hooks.
* Route/API protection checks for session existence.

Why
* Centralized auth/session management for private admin pages and APIs.

## Integration-SMTP-Email
### SMTP Email (Nodemailer)

What is used
* SMTP transport via nodemailer
* OTP code delivery email messages

How it is used
* During auth OTP flow, app sends verification codes to user email via configured SMTP credentials.

Why
* Enables passwordless/OTP login verification for staff/admin users.

## Integration-Prisma-SQLite
### Prisma + SQLite

What is used
* Prisma ORM client and schema models
* SQLite datasource in Prisma configuration

How it is used
* Inventory, activity log, users/sessions, and resource-related models are persisted through Prisma.

Why
* Gives typed data access and consistent schema/migrations for both admin and public modules.

## Integration-Font-Awesome
### Font Awesome

What is used
* @fortawesome/fontawesome-free icon set

How it is used
* Icons in navigation and UI action controls (home/reports/inventory/activity/etc.).

Why
* Improves scanability and usability in dashboard-style pages.

## Integration-ParadeDB-Search (verify in deploy)
### ParadeDB Search

What is used
* SQL full-text style search operator in resource query logic
* _paradedb_ package appears in dependencies

How it is used
* Resource search use-case runs SQL search expressions for query relevance.

Why
* Improves search quality/speed for public resource discovery.
