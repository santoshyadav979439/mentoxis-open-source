---
name: deploy-be-production
description: Deploy <YOUR_BACKEND_REPO> Firebase Cloud Functions to PRODUCTION (project <YOUR_PROD_FIREBASE_PROJECT>). Use when the user asks to deploy backend to prod, ship/release functions, or push backend changes live. Runs pre-deploy gates (tests, env-param check), deploys non-interactively, then smoke-tests the endpoints.
---

# Deploy backend to PRODUCTION (Firebase Cloud Functions)

Deploys `<YOUR_BACKEND_REPO>/functions` to the **production** Firebase project **`<YOUR_PROD_FIREBASE_PROJECT>`**.
This codebase handles **payments** — treat every deploy as hard-to-reverse and confirm before
the actual deploy.

All commands assume the repo root `<YOUR_BACKEND_REPO>/` (where `firebase.json` lives). If the
session is in the parent monorepo dir, `cd <YOUR_BACKEND_REPO>` first.

## 1. Preconditions (read-only — report findings, don't fix silently)
```bash
cd <YOUR_BACKEND_REPO>
git branch --show-current                 # confirm the branch the user expects to ship
git status --short                         # warn if the working tree is dirty
npx firebase login:list                    # must show a logged-in account; else tell the
                                           #   user to run `! npx firebase login`
cat .firebaserc                            # confirm project aliases
npx firebase use prod                      # switch to production project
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
`functions/.env.<YOUR_PROD_FIREBASE_PROJECT>`, or a non-interactive deploy **fails** and an interactive one
**hangs on a prompt**.
```bash
cd functions
grep -oE 'defineString\("([A-Z_]+)"' config/index.js | sed -E 's/.*"([A-Z_]+)"/\1/' | sort > /tmp/params.txt
grep -oE '^[A-Z_]+' .env.<YOUR_PROD_FIREBASE_PROJECT> | sort > /tmp/envkeys.txt
echo "Declared params missing from .env.<YOUR_PROD_FIREBASE_PROJECT>:"; comm -23 /tmp/params.txt /tmp/envkeys.txt
```
For any missing param: if it is meant to be optional with a code-level fallback (e.g.
`<YOUR_WEBHOOK_SECRET_PARAM>` falls back to `<YOUR_API_SECRET_PARAM>`), append an **empty** line and
tell the user; otherwise ask the user for the value. Never print secret values.
```bash
[ -n "$(tail -c1 .env.<YOUR_PROD_FIREBASE_PROJECT>)" ] && printf '\n' >> .env.<YOUR_PROD_FIREBASE_PROJECT>
printf 'PARAM_NAME=\n' >> .env.<YOUR_PROD_FIREBASE_PROJECT>
```

## 4. Confirm, then deploy
Confirm with the user: production project, the branch, and (if dirty/unmerged) that they
accept shipping uncommitted/feature-branch code. Then:
```bash
cd <YOUR_BACKEND_REPO>
npx firebase use prod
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
base="https://<YOUR_FUNCTIONS_REGION>-<YOUR_PROD_FIREBASE_PROJECT>.cloudfunctions.net"
for fn in <YOUR_SMOKE_TEST_FUNCTION_1> <YOUR_SMOKE_TEST_FUNCTION_2>; do
  echo "$fn -> $(curl -s -o /dev/null -w '%{http_code}' --max-time 20 "$base/$fn")"
done
```
The frontend's `NEXT_PUBLIC_FIREBASE_FUNCTION_URL` should be this same
`…cloudfunctions.net` base (the gateway routes to every function, including new ones).

## 6. Report back
- `✔  Deploy complete!` + any **newly created** function names/URLs.
- Reminder if production now runs an **unmerged** branch → suggest merging to the mainline.
- Reminder if a placeholder env param was added (e.g. empty `<YOUR_WEBHOOK_SECRET_PARAM>`) and
  what to set for the real value + redeploy.
