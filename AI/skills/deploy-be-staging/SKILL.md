---
name: deploy-be-staging
description: Deploy <YOUR_BACKEND_REPO> Firebase Cloud Functions to STAGING (project <YOUR_STAGING_FIREBASE_PROJECT>). Use when the user asks to deploy backend to staging, test a deploy, or verify functions before pushing to production. Runs pre-deploy gates (tests, env-param check), deploys non-interactively, then smoke-tests the endpoints.
---

# Deploy backend to STAGING (Firebase Cloud Functions)

Deploys `<YOUR_BACKEND_REPO>/functions` to the **staging** Firebase project **`<YOUR_STAGING_FIREBASE_PROJECT>`**.
Use staging to verify new/changed functions before promoting to production.

All commands assume the repo root `<YOUR_BACKEND_REPO>/` (where `firebase.json` lives). If the
session is in the parent monorepo dir, `cd <YOUR_BACKEND_REPO>` first.

## 1. Preconditions (read-only — report findings, don't fix silently)
```bash
cd <YOUR_BACKEND_REPO>
git branch --show-current                 # confirm the branch
git status --short                         # warn if the working tree is dirty
npx firebase login:list                    # must show a logged-in account; else tell the
                                           #   user to run `! npx firebase login`
cat .firebaserc                            # confirm staging = <YOUR_STAGING_FIREBASE_PROJECT>
npx firebase use staging                   # switch to staging project
```
If not logged in, stop and ask the user to run `! npx firebase login` (interactive login
cannot be done by the agent).

## 2. Pre-deploy gates (must pass before deploying)
```bash
cd functions
npm test                                   # node --test — all green
npx eslint handlers/ middleware/ utils/ config/ index.js | tail -5
```
Lint note: `eslint .` over the whole tree has pre-existing issues; only block on errors in
files this change touched. Tests failing → **do not deploy**; report and stop.

## 3. Check defineString params (avoids a mid-deploy hang)
Every `defineString(...)` param in `config/index.js` must have a value (even empty) in
`functions/.env.<YOUR_STAGING_FIREBASE_PROJECT>`, or a non-interactive deploy **fails** and an interactive one
**hangs on a prompt**.
```bash
cd functions
grep -oE 'defineString\("([A-Z_]+)"' config/index.js | sed -E 's/.*"([A-Z_]+)"/\1/' | sort > /tmp/params.txt
grep -oE '^[A-Z_]+' .env.<YOUR_STAGING_FIREBASE_PROJECT> | sort > /tmp/envkeys.txt
echo "Declared params missing from .env.<YOUR_STAGING_FIREBASE_PROJECT>:"; comm -23 /tmp/params.txt /tmp/envkeys.txt
```
For any missing param: if it is meant to be optional with a code-level fallback (e.g.
`<YOUR_WEBHOOK_SECRET_PARAM>` falls back to `<YOUR_API_SECRET_PARAM>`), append an **empty** line and
tell the user; otherwise ask the user for the value. Never print secret values.
```bash
[ -n "$(tail -c1 .env.<YOUR_STAGING_FIREBASE_PROJECT>)" ] && printf '\n' >> .env.<YOUR_STAGING_FIREBASE_PROJECT>
printf 'PARAM_NAME=\n' >> .env.<YOUR_STAGING_FIREBASE_PROJECT>
```

## 4. Deploy (no extra confirmation needed for staging)
Staging is safe to deploy freely — no payment risk. Deploy directly:
```bash
cd <YOUR_BACKEND_REPO>
npx firebase use staging
npx firebase deploy --only functions --non-interactive 2>&1
```
- `--non-interactive` makes it **fail fast** instead of hanging on a prompt.
- Do **not** use `--force` (it can delete cloud functions missing from the manifest).
- Deploys take a few minutes — run in the background and watch the output for
  `✔  Deploy complete!` or `Error` / `FirebaseError`.
- To limit blast radius, scope it: `--only functions:fnA,functions:fnB`.

## 5. Post-deploy smoke test
Auth-gated endpoints should return 401/405 unauthenticated (proves they're live and gated):
```bash
base="https://<YOUR_FUNCTIONS_REGION>-<YOUR_STAGING_FIREBASE_PROJECT>.cloudfunctions.net"
for fn in <YOUR_SMOKE_TEST_FUNCTION_1> <YOUR_SMOKE_TEST_FUNCTION_2>; do
  echo "$fn -> $(curl -s -o /dev/null -w '%{http_code}' --max-time 20 "$base/$fn")"
done
```
The frontend staging env `NEXT_PUBLIC_FIREBASE_FUNCTION_URL` should point to this
`…<YOUR_STAGING_FIREBASE_PROJECT>.cloudfunctions.net` base for staging testing.

## 6. Report back
- `✔  Deploy complete!` + any **newly created** function names/URLs.
- Suggest running the frontend against staging to verify end-to-end.
- If all good, suggest promoting to production with `/deploy-be-production`.
