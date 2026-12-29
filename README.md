# BizProof Namibia

An independent, local-first prototype for helping Namibian micro and small businesses organise supplier-readiness information.

## Current prototype
- Business identity and contact profile
- Supplier capability statement generator (print or save as PDF)
- Self-reported document register and review dates
- Basic income and expense log with CSV export
- Tender, RFQ, grant and contract opportunity tracker
- JSON backup and CSV exports
- Links to selected original procurement and SME-support sources
- Responsive workspace for desktop and mobile browsers

## Run locally
Open `index.html` in a modern browser. No build step or API key is required.

## Hosting
Static site on Render, published from the repository root.

## Data, privacy and limitations
- Data is stored in browser localStorage on one device.
- No user accounts, cloud sync, server-side database, tenant separation, encryption layer or server backup.
- The app does not upload documents, aggregate or verify tender notices, submit bids, calculate tax/VAT, or provide legal/accounting advice.
- Capability statements are generated from user-entered information. Document statuses are self-reported and unverified.
- Do not enter passwords, bank credentials, identity numbers or confidential procurement information.
- Requirements, eligibility and deadlines must be confirmed with the original issuing organisation.
- The readiness score is a workspace progress indicator only. It is not a credit, grant, tender or compliance assessment.

## Before a real customer pilot
Implement authentication, tenant isolation, server-side authorisation, encrypted storage, secure backups, role-based access, audit logs, retention/deletion controls, privacy notices, rate limiting and a reviewed security model. Perform security and usability testing on common Android devices and low-bandwidth connections.

## Product validation
This is an MVP prototype for supervised demonstrations and customer discovery. No buyer, donor or programme partner has endorsed or committed to purchasing it. The BizProof name is a working name and has not been cleared as a Namibian trademark.
