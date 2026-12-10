# Security policy

## Reporting a vulnerability

Report vulnerabilities privately through GitHub: https://github.com/nirholas/bitrefill-plugin/security/advisories/new. Please do not open a public issue for a security problem.

## Scope

These handlers receive Bitrefill credentials (a Personal API token, or a Business/Affiliate API ID and secret) in the request body and forward them to `https://api.bitrefill.com/v2`. They also create invoices that spend a Bitrefill balance or request crypto payment. Reports about credential leakage, request forgery, unintended spending, CORS misconfiguration or injection in the standalone storefront (`api/bitrefill-store/app.ts`) are in scope.

The code keeps no state and has no database. Issues in Bitrefill's own API or in the Vercel platform should be reported to those vendors.

## Supported versions

Only the latest commit on `main` is maintained.
