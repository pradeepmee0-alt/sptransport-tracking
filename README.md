# S P TRANSPORT — Customer Trip Tracking

This public repository hosts only the static customer tracking page for S P TRANSPORT. The Android application source remains in a separate private repository.

## Enable GitHub Pages (Android phone)
1. Open **Settings → Pages**.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. Open **Actions → Publish tracking website → Run workflow**.
4. Run from the `main` branch and wait for a green success mark.

Expected site URL: https://pradeepmee0-alt.github.io/sptransport-tracking/

The tracking page accepts a short-lived/revocable bearer token in the URL fragment and sends it to the Supabase Edge Function in a POST body. It removes the token fragment from browser history after reading it. Never publish service-role keys, app source, customer contact details, or freight prices here.

Deployment is manual. No workflow has been run yet.
