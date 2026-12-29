# BriefReady interactive prototype

## Run
1. Extract `BriefReady_Project.zip`.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox).
3. The app opens directly in the Client dashboard. Use “Switch to Freelancer” in the top bar to test the Freelancer workspace; no sign-in or login is required.
4. Data is saved in this browser using localStorage. Use the same browser to see your changes.

## Included
- Dual Client / Freelancer demo workspaces
- Project list, create-project flow and sample projects
- Freelancer discovery with illustrative skill-match percentages
- AI brief analyser prototype: confirmed / unclear / missing classification, smart-question prompts, editable brief and completeness score
- Chat demo, project tracker, team task assignment, expense ledger, 50/50 payment summary and mutual handover approval
- Uploaded visual references integrated into the app
- Role-specific client/freelancer navigation and settings
- Client read-only project tracking with feedback and prototype requests
- Client finance view shows the agreed project budget and payment milestones only; freelancer expense records and the expense sheet are hidden from the client workspace
- Freelancer finance view retains the editable expense ledger
- Freelancer risk screening, mitigation suggestions and skills-based team allocation
- Freelancer profile with project history and AI-assisted brief expansion

## Important prototype limitations
This is a working front-end demonstration, not a deployed multi-user production service. Accounts are browser-local demo identities; passwords are not sent to a server. OAuth providers, Gmail OTP, real-time cross-user messaging, actual AI/LLM analysis, file storage, payment processing, secure signatures, notifications and cloud database persistence need backend services and API credentials. AI classification, brief expansion, risk screening, team allocation and match scores use illustrative browser-side demo logic, not a real AI service or guarantees. No real payments are processed.

## Latest interface updates
- AI Brief Studio is available to both Client and Freelancer roles. It summarizes the entered idea and generates focused follow-up questions using browser-side analysis.
- Brief Studio and project creation include Camera, Photos and Files attachment pickers.
- Messages includes a working local AI-assistant panel and Camera, Photos and Files attachment pickers for chat and assistant use.
- Freelancer Finance includes a finance-management assistant and Camera, Photos and Files attachment pickers.
- Attachment pickers are browser-local selections; files are not uploaded to a server or retained after leaving the page.
- The assistants and brief analyzer are local rule-based demo features, not a hosted LLM. Production-grade AI responses and secure attachment processing require an AI API/backend and file-storage service.

## Requested workspace updates
- Removed the duplicate Handover item from the Freelancer workspace; the single Handover link sits immediately above My Profile.
- Added a client-side Approval workspace with scope/timeline/budget confirmations, configurable advance percentage, payment-method selection and an electronic signature confirmation at the bottom.
- Added client-only advance payment and final-balance payment actions in Approval and Handover. These record prototype transactions locally; they do not transfer real funds.
- Removed project creation access from the Freelancer workspace and guarded the create action so only Client role can create projects.
- Removed Apply now actions from the Freelancer My Profile project-history sections.
- Expanded AI Brief Studio output with solution recommendations, suggested modules, design/technology guidance, delivery steps and clarification questions using local rule-based analysis.

## Payment and signature security note
The payment and signature UI is a front-end prototype only. A real payment gateway requires a merchant account, server-side order creation, verified payment webhooks and secure transaction storage. A legally robust e-signature workflow requires an appropriate signature provider and identity/audit controls. Do not use the local prototype records as proof of actual payment or legally verified signature.


## Requested updates in this revision
- Freelancer Messages now labels the conversation selector **Select clients** and lists client names associated with projects. Client Messages retains **Select freelancers**.
- Approval now provides a digital-signature capture for both roles, including the signer name, consent confirmation and a timestamped local approval-history entry.
- The freelancer alone sets and saves the advance-payment percentage in Approval. The client sees the saved percentage and can select a payment method (UPI, card, net banking or wallet) without changing the percentage.
- Login now includes a six-digit email OTP verification step before entering the workspace.

## Important verification limits
- This is still a static, browser-local prototype. The OTP is generated locally and displayed on the verification screen for testing; it is **not sent through Gmail**. Actual Gmail OTP delivery needs a server-side authentication flow and configured email provider. Do not use this demo OTP as production authentication.
- Payment choices and payment records are simulated locally. They do **not** charge a card, UPI account or bank account. Live payments need a gateway merchant account, secure backend order creation and verified payment webhooks.
- Digital signatures are local consent/name records, not provider-verified or legally certified e-signatures. A production signature flow needs an e-signature provider and audit/identity controls.
- Changes are persisted in the current browser's localStorage and are not synchronized between different users or devices.


## Additional requested updates
- Freelancer My Profile now displays Bio, Skills, Experience, Portfolio and Previous Projects.
- Freelancer profile editing includes a portfolio URL and optional previous-projects field, alongside the existing bio, skills and experience fields. Data is saved in browser local storage.
- Approval includes a large draw-to-sign area for both Client and Freelancer roles. Each role can draw a signature, enter their name, confirm consent and save a timestamped local signature record.
- This remains a front-end prototype: signatures are local records, not legally certified e-signatures or server-synchronized records.

## Run the updated project in VS Code
1. Extract the ZIP file.
2. Open the `briefready_app` folder in Visual Studio Code.
3. Open `index.html`.
4. Recommended: install the **Live Server** extension, right-click `index.html`, and select **Open with Live Server**.

You can also open `index.html` directly in Chrome, Edge or Firefox. Demo data is stored in that browser's local storage.
- Freelancer profile skill tags now display small category icons. Completing OTP login for the same email preserves previously saved profile fields in browser local storage.

## Inbox: applications and invitations
- Added a dedicated **Inbox** item to both Client and Freelancer workspaces.
- Client Inbox lists freelancer applications for client-posted projects, with direct links to the project brief and applicant profile. Clients can shortlist or decline each application.
- Freelancer Inbox lists project invitations from clients, with direct access to project details and accept/decline actions.
- Included multiple sample applications and invitations so both roles have populated Inbox views on first run.
- Applying to a project creates an application notification; inviting a freelancer creates an invitation notification. Inbox records and statuses persist in browser local storage.
- Open the project in multiple tabs of the same browser to receive localStorage storage-event updates in the other tab.

**Realtime scope:** this update provides working browser-local notifications and cross-tab refresh. It is not a multi-user internet service: separate browsers/devices do not share notifications. True cross-device realtime delivery requires a backend, user accounts/authorization, a database and a realtime channel (for example WebSockets or a managed realtime service). The existing project is intentionally kept as a static front-end prototype; no unrelated features were changed.


## Freelancer profile onboarding update
- After a Freelancer completes the existing login and six-digit demo OTP verification, a dedicated profile-completion screen now appears before the dashboard.
- The onboarding screen collects a professional bio, multiple comma-separated skills (displayed with category icons), experience or Fresher status, an optional portfolio URL, and optional previous-project details including role, tools and outcomes.
- Submitting the form validates required fields and the portfolio URL, saves the profile to browser localStorage, marks onboarding complete, and opens the freelancer dashboard.
- Returning users with a completed profile go directly to the workspace. Existing profile details remain available for editing from My Profile / Edit profile details.
- This onboarding and account flow remains a browser-local demo; it is not server-backed authentication or cross-device profile storage.

## Round 3 feature layer (this revision)
- Project-scoped team roster with add, edit, remove and task assignment controls.
- Freelancer-to-freelancer offer workflow with project work details, payout, accept/decline and a separate approval state.
- Project-filtered messaging workspace, searchable contacts, direct conversation records, message request handling and a message-clarity assistant.
- Expectation Gap Review on Messages and active project details, with client expectation / freelancer understanding comparison and saved review history.
- AI Brief Studio export action; the legacy requirement-classification and bottom expectation-gap panels are removed from the Studio view.
- Expanded checkout preview with UPI merchant VPA, QR preview, Google Pay, PhonePe, Paytm, BHIM, card and net-banking choices, plus advance/final milestone selection.
- Freelancer project tracker progress evidence upload and client approval / change-request workflow.
- Browser-local storage for the added records, separated by project where applicable.

## Important Round 3 limitations
This remains a single-page browser prototype, not a real-time multi-user production service. The new team offers, message requests, direct messages, expectation reviews, progress approvals, checkout records and uploaded-file metadata are stored only in the current browser's localStorage. They do not synchronize between separate accounts or devices. The UPI QR is a payment-intent preview and is not proof of payment. Card fields are demonstration UI only; do not enter real card details. No card data is transmitted or stored. Real UPI/card/net-banking payments require a merchant account, backend order creation, provider-hosted/tokenized checkout, server-side signature verification and webhooks. Actual AI/LLM inference requires a configured model API and secure backend; local assistant suggestions are illustrative rule-based guidance, not a trained ChatGPT-equivalent model. Uploaded project files are selected in the browser but are not securely uploaded or persisted to cloud storage.


## Requested round-3 feature additions (browser demo)
- Approval and final handover checkout now offer UPI apps, UPI ID, credit card, debit card, EMI and e-wallet flows. UPI ID validation and a demo QR preview are included; card number (Luhn), expiry and CVV format are checked before a demo OTP step.
- A local demo OTP confirmation records the payment milestone. Wallet balance can be used for a demo checkout.
- Freelancer Team Members includes **Appoint another freelancer** with name, assigned work, agreed payout and due date.
- Settings includes profile fields (photo URL, name, Gmail, skills, experience, portfolio, bio and previous projects), project lists, light/dark appearance, wallet top-up with demo OTP, and saved bank / merchant UPI details.
- Saved merchant UPI details can display a shareable UPI QR preview in the freelancer Approval and Handover workspaces.

## Critical production boundary
These additions make the front-end flows interactive, but **they are not a real payment gateway**. The QR is a UPI payment-intent preview; no payment provider confirms settlement. The OTP is generated and displayed locally for demonstration and is not sent by SMS/email. Card data is validated in the browser only and is not submitted to a PCI-compliant provider. Do not enter real card details, CVV, bank credentials or use this prototype to collect real money. Production payments require a backend, gateway merchant account (for example Razorpay/Cashfree/PayU), server-side order creation, provider-hosted/tokenized card entry, OTP/3DS handled by the provider, signed webhook verification and secure payout onboarding. Wallet top-ups also remain simulated.

## Round 3 Settings update
- Settings now displays a compact profile summary with an **Edit profile details** button. The profile form opens only when requested and can be closed without changing saved details.
- Settings displays live browser-local counts for **Projects completed**, **Projects in progress** and **Projects applied for**. Counts are calculated from the existing project statuses and application records.
- Existing Appearance, Wallet and Default bank / UPI settings are retained.

## Run in VS Code
1. Extract the ZIP and open the `briefready_app` folder in VS Code.
2. Open the integrated terminal in that folder.
3. Run `python -m http.server 5500` (Windows alternative: `py -m http.server 5500`).
4. Open `http://localhost:5500` in your browser.
5. To stop the local server, press `Ctrl+C` in the terminal.

This project is a static HTML/CSS/JavaScript app; no npm install or build command is required.

## Round 3 updates
- Direct dashboard launch; demo sign-in / OTP screen is bypassed.
- Seeded demo directory expands to at least 15 projects and 20 freelancers.
- Dashboard, project discovery, freelancer discovery and project messaging include searchable data.
- Project detail views include an expectation-gap checklist and clarity score.
- Freelancer Team Members offers send formal scope, payout and due-date requests to the freelancer Inbox; acceptance records the appointment.
- Freelancer Settings lists completed, in-progress and applied project groups with view/manage actions, transaction history and AI Brief Studio history.
- Client and freelancer Settings show local demo transaction records; project payment events are labelled as simulated.
- AI Brief Studio analysis sessions are stored in browser-local history.
- Three sample freelancer appointment requests are seeded in the Freelancer Inbox.
- Project Tracker includes a demo prototype preview and a client-side approval action.

## Run in VS Code
1. Extract the ZIP.
2. Open the `briefready_app` folder in VS Code.
3. Open `index.html` and use **Open with Live Server** (recommended), or open `index.html` directly in a browser.
4. No npm install or build step is required.

This remains a front-end demonstration using browser localStorage. Real multi-user real-time sync, hosted database history, production AI, file upload/storage, payment settlement and notifications require a backend and service credentials. Demo actions do not transfer real funds.


## Run the updated Round 3 project in VS Code

This is a static HTML/CSS/JavaScript project; no npm install is required.

1. Extract `BriefReady_Round3_Updated.zip`.
2. Open the extracted `briefready_app` folder in VS Code.
3. Open the VS Code terminal (`Terminal` → `New Terminal`).
4. Run this command on Windows:

```powershell
py -m http.server 5500
```

If `py` is not available, use:

```powershell
python -m http.server 5500
```

5. Open `http://localhost:5500` in your browser. Keep the terminal running while using the app. Press `Ctrl+C` to stop the server.

The prototype stores demo workspace data in the browser's local storage. Use the same browser profile to retain your local demo changes.


## Additional Round 3 updates in this build
- Project details now include an AI Brief Studio destination that opens the complete existing AI Brief Studio interface for the selected project.
- Project Tracker no longer displays the project progress approval request section.
- Inbox items and project details include a Report action with eight report categories and optional supporting details. Reports are stored in the current browser only.
- Handover includes a client-to-freelancer or freelancer-to-client rating form. Dashboard rating averages are calculated only from ratings actually submitted; an unrated category displays “No ratings yet”.
- Project teams are populated using existing freelancer records, with at least five linked freelancer records per project where the existing roster permits. Team membership, reports and ratings are browser-local demo records.
- Count labels are derived from the current project/freelancer records rather than fixed “20+” wording.

## Important production note
This ZIP remains a front-end prototype. Local reports, ratings, messages and team assignments are not shared across devices and are not independently verified. A real multi-user Round 3 deployment still requires a backend, authentication, database, authorization, moderation/report handling and production messaging services. The app does not claim that local demo actions are live services.
