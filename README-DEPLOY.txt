PRINT SHOP CUSTOMER WEBSITE ONLY

This folder contains only the public customer-facing website files. It does not contain the Electron desktop app, dashboard, printer agent, database schema, Supabase functions, or build files.

GitHub Pages deployment (simple branch method):
1. Create a PUBLIC GitHub repository, for example printshop-customer.
2. Upload index.html and config.js to the repository root (not inside another folder).
3. Commit the files to the main branch.
4. Open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select Branch: main and Folder: /(root), then Save.
7. Wait for GitHub Pages to publish the site.

The website URL will be https://YOUR-GITHUB-USERNAME.github.io/printshop-customer/
Use that URL as the Customer Website HTTPS URL in the desktop app.

Security: config.js contains only the Supabase project URL and public publishable key. Never add a Supabase secret or service_role key here.

Before customer use, deploy the required Supabase Edge Functions and verify the app end-to-end.
Deployment refresh
