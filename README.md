# slackbrain: Inhouse Media Knowledge Base

This repo is the single source of truth for company info, services and pricing, client FAQs, and internal SOPs at **Inhouse Media** ([bookinhouse.com](https://www.bookinhouse.com/)). Our Slack bot reads these files to answer team and client questions, so keep them accurate.

## Index

### Company info
- [Company Overview](company-info/overview.md): who we are, mission and values, founder, team, contact details, service area, links, and a privacy summary.
- [Services, Packages & Pricing](company-info/services.md): every service, package and add-on price by square footage, turnaround times, and booking, cancellation, revision, hosting, and licensing policies.

### Client FAQs
- [Client FAQs](client-faqs/faqs.md): the FAQs published on our website, plus practical client Q&A based on our published pricing and Terms of Use.

### SOPs
<!-- SOP_INDEX_START -->
- [Appointment Confirmation & Pre-Shoot Experience](sops/appointment-confirmation-pre-shoot-experience.md)
- [Care Calls & Client Experience](sops/care-calls-client-experience.md)
- [Handling Incoming Communications](sops/handling-incoming-communications.md)
- [Manual Scheduling & Emergency Booking](sops/manual-scheduling-emergency-booking.md)
- [Morning Workflow Overview and Urgent Response Strategies](sops/morning-workflow-overview-and-urgent-response-strategies.md)
- [New Client Intake & Onboarding](sops/new-client-intake-onboarding.md)
- [NPS Scores & Complaint Escalation](sops/nps-scores-complaint-escalation.md)
- [Order Verification](sops/order-verification.md)
- [Schedule Optimization & Efficiency](sops/schedule-optimization-efficiency.md)
- [Updating Property Details and Descriptions](sops/updating-property-details-and-descriptions.md)
- [Weather Cancellations & Rescheduling](sops/weather-cancellations-rescheduling.md)
<!-- SOP_INDEX_END -->

## How to update this repo

1. **Edit in GitHub.** Open the file, click the ✏️ pencil, make your change, and click **Commit changes** with a short note (e.g., "Update twilight pricing").
2. **One topic per file.** Add new SOPs as `sops/<short-kebab-case-name>.md` and new FAQ topics to `client-faqs/`. Then add a link to the file in the index above.
3. **Use plain Markdown.** Use `#` headings, numbered steps, and tables. Put screenshots in `sops/assets/` and link them like `![step 3](assets/my-image.png)`.
4. **Keep pricing and policies in sync with the website.** When prices or terms change on bookinhouse.com, update `company-info/services.md` and `client-faqs/faqs.md` the same day.
5. **Never commit secrets.** No passwords, API keys, card numbers, or login codes. Point to the password manager instead (e.g., "Login: see the team password manager").
6. Changes are live for the Slack bot as soon as they're committed. No other step is needed.
