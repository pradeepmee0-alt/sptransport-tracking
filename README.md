# S P TRANSPORT — Customer Trip Tracking

This public repository hosts only the static customer tracking page for S P TRANSPORT. The Android application source remains in a separate private repository.

## Deployment status
GitHub Pages is enabled with GitHub Actions. The static tracking website was successfully deployed from `main` on 30 November 2026.

Published site: https://pradeepmee0-alt.github.io/sptransport-tracking/

For a new deployment, open **Actions → Publish tracking website → Run workflow** and run it from `main`.

The tracking page accepts a short-lived/revocable bearer token in the URL fragment and sends it to the Supabase Edge Function in a POST body. It removes the token fragment from browser history after reading it. Never publish service-role keys, app source, customer contact details, or freight prices here.

Deployment is manual; the current deployment is published. The public tracking Edge Function must be deployed separately after staging migration validation and approval.
