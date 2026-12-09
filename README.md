# NPP Campaign Landing Pages

Source repository for the three New Paradigm Projects (NPP) roofing campaign landing pages.

## Campaign pages

- `/npp/storm-damage/` — Storm Damage Roof Inspection
- `/npp/preventative-roof-inspections/` — Preventative Roof Inspections
- `/npp/roof-repairs-maintenance/` — Roof Repairs & Maintenance

## Consent and legal presentation

All three pages now include:
- Links to the existing NPP [Privacy Policy](https://www.newparadigmprojects.com/privacy) and [Terms of Use](https://www.newparadigmprojects.com/terms).
- A separate enquiry-related contact permission immediately before the final request review.
- A separate optional marketing SMS opt-in, unchecked by default. Declining marketing consent does not prevent the visitor from continuing.
- Marketing SMS disclosure including frequency/rates language and STOP/HELP instructions.
- Hidden field names prepared for GoHighLevel mapping:
  - `marketingSmsConsent`
  - `marketingSmsConsentTimestamp`
  - `marketingSmsConsentWordingVersion`
  - `consentSource`
  - `campaignName`
  - `enquiryContactConsent`
- Campaign attribution values:
  - Storm damage: `META – STORM DAMAGE`
  - Preventative inspections: `META – PREVENTATIVE ROOF INSPECTIONS`
  - Roof repairs: `META – ROOF REPAIRS`

The optional marketing checkbox is not preselected. The page writes the marketing consent timestamp and wording version in the browser only when the visitor checks the box and continues. Those values are not transmitted or persisted until the GoHighLevel submission integration is implemented.

## GoHighLevel integration status

The old visible “not connected to GoHighLevel” banner has been removed. The pages are **prepared for integration, not integrated**.

The current HTML still runs the eligibility preview locally. It does not create or update GoHighLevel contacts, submit consent records, reserve appointment slots, create calendar bookings, or send notifications. The booking time choices are preferences only; NPP must confirm availability.

Do not publish these as live lead-capture or booking pages until the GoHighLevel form/submission and booking integrations are connected and end-to-end tested. In particular, the final submission must occur after the consent controls are displayed, and the four marketing consent fields must be mapped to the corresponding NPP contact custom fields. Do not treat enquiry-related contact permission as marketing SMS consent.

## Deployment

Static HTML pages are located at the same route paths used by the current deployment. No build step is required.
