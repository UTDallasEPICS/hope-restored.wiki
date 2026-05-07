Better Auth is a lightweight, open-source authentication and authorization system used to manage user access to the admin dashboard (private application).

- Website: https://www.better-auth.com/
- Type: Self-hosted authentication library
- Language: TypeScript/JavaScript
- Integration Level: Core (required for admin/staff access)



User Registration & Login
- User can create accounts with email and password
- Email verification (optional)
- Password reset functionality
- Secure session management

OAuth Integration
- Google OAuth sign-in support
- Can be extended for other OAuth providers
- Links OAuth accounts to existing users

Session Management
- Creates secure sessions after successful login
- Session tokens stored securely
- Automatic session expiration
- Support for multiple concurrent sessions


1. User Visits Login Page

User navigates to http://localhost:3000
Page redirects to: /api/auth/login


2. User Submits Credentials

Email: user@example.org
Password: (secure)

Sent to: POST /api/auth/login


3. Better Auth Validates Credentials

Checks email/password against database
Verifies password hash


4. Role Assignment

Email checked against environment variables:
- BETTER_AUTH_ADMIN_EMAILS
- BETTER_AUTH_STAFF_EMAILS

Role assigned accordingly

5. Session Created

Session token generated
Stored securely in HTTP-only cookie
User agent and IP address recorded


6. User Redirected to Dashboard

Authenticated user sees appropriate dashboard
Role determines which pages are visible
