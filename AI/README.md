# AI Skills

Cursor Agent Skills used to automate Mentoxis development workflows. Copy these into your project's `.cursor/skills/` or `.claude/skills/` directory and replace the placeholders with your own values.

## Placeholders to replace

| Placeholder | Example (Mentoxis) | Description |
|---|---|---|
| `<YOUR_BACKEND_REPO>` | `bookmytime-be` | Backend repo folder name |
| `<YOUR_STAGING_FIREBASE_PROJECT>` | `mentoxis-be` | Staging Firebase project ID |
| `<YOUR_PROD_FIREBASE_PROJECT>` | `bookmytime-ef190` | Production Firebase project ID |
| `<YOUR_FUNCTIONS_REGION>` | `us-central1` | Cloud Functions region |
| `<YOUR_SMOKE_TEST_FUNCTION_1>` | `checkPremiumAccess` | Auth-gated endpoint for smoke test |
| `<YOUR_SMOKE_TEST_FUNCTION_2>` | `getPremiumProgress` | Second smoke-test endpoint |
| `<YOUR_WEBHOOK_SECRET_PARAM>` | `RAZORPAY_WEBHOOK_SECRET` | Optional webhook secret env param |
| `<YOUR_API_SECRET_PARAM>` | `RAZORPAY_SECRET` | Fallback API secret env param |

## Available skills

| Skill | Path | When to use |
|---|---|---|
| **Deploy backend → staging** | `skills/deploy-be-staging/` | Ship functions to staging for QA |
| **Deploy backend → production** | `skills/deploy-be-production/` | Promote tested functions to prod |

## Usage in Cursor

1. Copy a skill folder into your project (e.g. `.cursor/skills/deploy-be-staging/`).
2. Replace all `<YOUR_*>` placeholders with your project values.
3. Invoke with `/deploy-be-staging` or `/deploy-be-production`, or ask the agent to deploy.
