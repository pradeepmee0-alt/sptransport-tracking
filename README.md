# S P TRANSPORT — Customer Trip Tracking

This public repository hosts only the static customer tracking page for S P TRANSPORT. The Android application source remains in a separate private repository.

## Deployment status
GitHub Pages is enabled with GitHub Actions. The static tracking website was successfully deployed from `main` on 30 November 2026.

Published site: https://pradeepmee0-alt.github.io/sptransport-tracking/

For a new deployment, open **Actions → Publish tracking website → Run workflow** and run it from `main`.

The tracking page accepts a short-lived/revocable bearer token in the URL fragment and sends it to the Supabase Edge Function in a POST body. It removes the token fragment from browser history after reading it. Never publish service-role keys, app source, customer contact details, or freight prices here.

Deployment is manual; the current deployment is published. The public tracking Edge Function must be deployed separately after staging migration validation and approval.


## Staging tracking page

A separate staging-only page is maintained at:

https://pradeepmee0-alt.github.io/sptransport-tracking/staging/

Source: `site/staging/index.html`

It calls only the Staging Supabase Edge Function at
`https://emoophzembdogowrynxr.supabase.co/functions/v1/public-freight-tracking`.
It is marked `noindex,nofollow` and visibly labelled as a test site. The existing root URL and its Production endpoint remain unchanged.

To publish both the unchanged Production root and the added Staging path, run **Actions → Publish tracking website → Run workflow** from the `main` branch. This repository uses a manual Pages deployment workflow.

## Privacy policy

`site/privacy.html` is the My Loads privacy policy and account deletion form: https://pradeepmee0-alt.github.io/sptransport-tracking/privacy.html

It is published automatically when it changes on `main`.
