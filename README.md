# Cloudflare Worker CI/CD demo (GitHub Actions)

This is a tiny Cloudflare Worker API + GitHub Actions pipeline:

- On every **push** and **pull request**: run TypeScript typecheck + unit tests
- On **push to `main`** (after CI passes): deploy to **Cloudflare Workers**

## Endpoints

- `GET /` → `{ "message": "Welcome! Use /health for a health check and /hello?name=YourName for a greeting." }` (default hint)
- `GET /health` → `{ "ok": true }`
- `GET /hello?name=Ada` → `{ "message": "Hello, Ada!" }`

## Local commands

```bash
npm install
npm test
npm run typecheck
```

To run locally with Cloudflare tooling:

```bash
npm run dev
```

## GitHub Actions workflow

The workflow lives at `.github/workflows/ci-cd.yml`.

- **CI job** runs on `pull_request` and `push`
- **Deploy job** runs only when the event is `push` and the branch is `main`

## Deploy setup (Cloudflare + GitHub secrets)

### 1) Create a Cloudflare API token

In Cloudflare dashboard: **My Profile → API Tokens → Create Token**.

Use either:

- **Edit Cloudflare Workers** template, or
- A custom token with **least privilege** like:
  - **Account** → **Workers Scripts** → **Edit**
  - (Optional, if you later add routes) **Account** → **Workers Routes** → **Edit**

This token is used by `wrangler deploy`.

### 2) Get your Cloudflare Account ID

You can find it in the Cloudflare dashboard (right sidebar in many pages) or via `wrangler whoami` on your machine.

### 3) Add GitHub repository secrets

In GitHub repo: **Settings → Secrets and variables → Actions → New repository secret**.

Add:

- `CLOUDFLARE_API_TOKEN`: the token created above
- `CLOUDFLARE_ACCOUNT_ID`: your Cloudflare account id

### 4) Datadog DORA metrics (optional)

When the deploy job runs, it sends a deployment event to [Datadog DORA Metrics](https://docs.datadoghq.com/dora_metrics/) so you can track deployment frequency, change lead time, and related metrics.

- **Required:** Add `DD_API_KEY` (your [Datadog API key](https://app.datadoghq.com/organization-settings/api-keys)) as a repository secret.
- **Optional:** Add `DD_SITE` if you use a non-US1 site (e.g. `datadoghq.eu` for EU). If unset, the workflow uses `datadoghq.com`.

In Datadog, enable **API or CLI** as the Deployments event data source under **CI → DORA Metrics → Settings**. See [Set up DORA Metrics](https://docs.datadoghq.com/dora_metrics/setup/) for details.

## How the CI/CD flow works

- Push code / open PR → GitHub Actions runs `npm ci`, `npm run typecheck`, `npm test`
- Merge PR to `main` → GitHub Actions runs the same checks, then runs `npm run deploy` (which executes `wrangler deploy`)

## Troubleshooting

### Deploy fails: "You need to register a workers.dev subdomain" / "You can either deploy your worker to one or more routes..."

If you see:

```text
▲ [WARNING] You need to register a workers.dev subdomain before publishing to workers.dev
? Would you like to register a workers.dev subdomain now?
🤖 Using fallback value in non-interactive context: no
✘ [ERROR] You can either deploy your worker to one or more routes by specifying them in your wrangler.toml file, or register a workers.dev subdomain here: ...
```

**Cause:** The worker has nowhere to deploy: you have no `routes` in `wrangler.toml` and no **workers.dev** subdomain. In CI, Wrangler cannot prompt interactively, so it defaults to "no" and the deploy fails.

**Fix (one-time):** Register a workers.dev subdomain in the Cloudflare dashboard:

1. Go to **Cloudflare Dashboard** → **Workers & Pages**.
2. In the right-hand sidebar, find **"Your subdomain"** or **"workers.dev"** and click **Set up** / **Register** (or open the onboarding link from the error: `https://dash.cloudflare.com/<your-account-id>/workers/onboarding`).
3. Choose a subdomain (e.g. `mycompany`). Your workers will then be available at `*.mycompany.workers.dev`.
4. Re-run the deploy; it will succeed and the worker will be at `https://<worker-name>.<your-subdomain>.workers.dev`.

Your **Account → Cloudflare Workers Scripts → Edit** token permission is sufficient for workers.dev; no extra permissions or `wrangler.toml` changes are required.

