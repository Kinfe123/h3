# Docs Cloud Setup

This PR connects the existing docs app to Docs Cloud without replacing the docs content.

## What this PR adds

- `docs.json` configures the docs root and draft PR publishing.
- Analytics is not enabled by this PR because it was turned off during import.
- The generated project id can still be used later if this project enables analytics.
- `.env.docs-cloud.example` documents the production environment variable the docs app needs.

## Finish the setup

1. Open Docs Cloud and go to Settings -> API Keys.
2. Create an API key with the default project, docs, and jobs scopes.
3. Add the key to production as `DOCS_CLOUD_API_KEY`.
4. Skip the analytics environment variables unless this project turns analytics on later.
5. To enable analytics later, set `cloud.analytics.enabled` to `true` in `docs.json`.
6. Copy the generated project id from Docs Cloud and add it to production as `NEXT_PUBLIC_DOCS_CLOUD_PROJECT_ID`.
7. Do not commit the real key. Keep `.env.docs-cloud.example` as the checked-in reference.

## Config review

- Docs root: `apps/docs`
- Publish base branch: `main`
- Publish mode: `draft-pr`
- Preview deploys: not requested by this setup PR
- Analytics: disabled
