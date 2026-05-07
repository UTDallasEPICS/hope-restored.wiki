Staff users have access to inventory management features and can view reports but cannot edit community resources or manage users. Their primary responsibilities are:
- Managing daily inventory operations
- Performing item checkouts
- Viewing inventory reports and trends
- Responding to resource inquiries (view only)
- Assisting with data entry and updates


Accessing the Admin Dashboard

Pages Involved: Login Page → Home Page

 Steps:
1. Navigate to `http://localhost:3000` (or production URL)
2. Click "Login" button
3. Enter staff email (must be in BETTER_AUTH_STAFF_EMAILS environment variable)
4. Complete authentication (password or OAuth)
5. System automatically redirects to Dashboard/Home page
6. Staff menu options appear in navigation (limited compared to admin)
