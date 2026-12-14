# idfy-cmp-gtm-template

Google Tag Manager template for Privy's cookie management platform. It sends Google Consent Mode v2 signals from the visitor's Privy consent.

## Setup

Fire the **Privy CMP** tag on two triggers:

1. **Consent Initialization - All Pages**
2. **Custom Event** `privy_consent_update`, which the Privy banner pushes whenever it writes the stored choice

Basic or advanced Consent Mode is decided by how your Google tags are set up in the container. The template only sends consent signals. Privy's banner still blocks non-Google tags, and Google endpoints other than `googletagmanager.com`, by their Privy category.

## What it does

On Consent Initialization:

- sets the Privy developer ID (`developer_id.dMmRhY2`), plus `ads_data_redaction` and `url_passthrough` when enabled
- sets a global default: every consent type denied except `security_storage`
- sets one default per **Region defaults** row
- adds `wait_for_update` to every default when **Wait for update** is set
- reads the stored choice (the `privyConsent` cookie, then `localStorage`). A choice past the banner's `privyConsentExpiresAt` stamp counts as unanswered. If the visitor has answered, sends an update and pushes `privy_consent_applied`.

A visitor has answered when the stored choice has `update: true`, or grants any category. A visitor the banner asks again keeps their earlier choice until they answer. A visitor who hasn't answered gets no update, so the defaults stand.

On `privy_consent_update`, it reads the stored choice and, if the visitor has answered, sends an update and pushes `privy_consent_applied`. It does not set defaults again.

The consent update is sent on every run, so the visitor's choice is restored if something else on the page changed it. `privy_consent_applied` is pushed once per choice per page load: if the stored choice accepts the same Privy categories as the one already pushed on this page, the event is not pushed again. Tags on `privy_consent_applied` fire again only when the visitor's choice changes. Saving the same choice again pushes nothing, so after a re-ask the page's `consent_state.update` can stay `false` even once the visitor confirms.

## Fields

| Field | Default | Notes |
| --- | --- | --- |
| Region defaults | none | ISO 3166-2 codes, comma separated (`IN`, `US-CA`). Invalid codes are ignored. If a code is in more than one row, the last row applies. |
| Privy category for each consent type | `ad_*` → MARKETING, `analytics_storage` → ANALYTICS, `functionality_storage` / `personalization_storage` → FUNCTIONAL | A type is granted only when its category is accepted. `security_storage` is always granted. |
| Redact ads data | off | Applies only while `ad_storage` is denied. |
| URL passthrough | off | Decorates internal links whether or not consent is granted. |
| Wait for update | empty | Milliseconds Google waits for an update. Leave empty unless something else updates consent after the page loads. |

A tag upgraded from v3 with no new fields set sends the same consent as v3, with two differences: the developer ID is added, and a visitor who hasn't answered gets no update (v3 sent them an all-denied one).
