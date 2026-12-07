# Automation

Version-controlled "brains" and runners for the site's content automations. This folder is
**excluded from the published site** (see `exclude:` in `_config.yml`).

## Contents

| File | Purpose |
|------|---------|
| `health-briefing-agent.md` | Instruction set / system prompt for the daily **Health** briefing agent. |
| `memories.md` | Long-term memory for the **Health** agent. |
| `azure-blog-agent.md` | Instruction set / system prompt for the weekly **Azure** blog agent. |
| `azure-memories.md` | Long-term memory + topic backlog for the **Azure** agent. |
| `scripts/generate_azure_post.py` | Python generator: Azure OpenAI -> `_posts/*.md` (used by the Azure GitHub Action). |
| `scripts/generate_health_briefing.py` | Python generator: Azure OpenAI -> `health/briefings/*.json` + updates `health/index.json` (used by the Health GitHub Action). |
| `scripts/requirements.txt` | Python deps for both generators. |
| `runbooks/Publish-AzureBlogPost.ps1` | Azure Automation runbook: generate the Azure post + open a PR via the GitHub API. |
| `runbooks/Publish-HealthBriefing.ps1` | Azure Automation runbook: generate the Health briefing + open a PR via the GitHub API. |
| `../.github/workflows/publish-azure-post.yml` | GitHub Actions **manual fallback**: Azure post -> review PR. |
| `../.github/workflows/publish-health-briefing.yml` | GitHub Actions **manual fallback**: Health briefing -> review PR. |
| `cursor-agent-prompts.md` | Paste-ready prompts to run both as **Cursor Agent Automations** (Option C). |
| `cursor-automation-prefills/` | JSON payloads for the Cursor Automations editor. |

**Primary publisher is Option C (Cursor Agent Automations).** Health commits straight to
`main` daily; Azure opens a weekly review PR. Options A/B are manual fallbacks (no schedule)
that still need Azure OpenAI secrets.

---

## Secrets & variables (one set powers everything)

Both workflows (`publish-azure-post.yml` and `publish-health-briefing.yml`) read the **same**
configuration, so you only set it once. Add it under **Settings -> Secrets and variables ->
Actions**:

**Secrets** (tab: _Secrets_) — sensitive, never printed:

| Name | Example | Notes |
|------|---------|-------|
| `AZURE_OPENAI_ENDPOINT` | `https://my-aoai.openai.azure.com` | Your Azure OpenAI resource endpoint. |
| `AZURE_OPENAI_API_KEY` | `­­­­­­­­­…` | Key from the Azure OpenAI resource (or use OIDC + AAD instead). |
| `AZURE_OPENAI_DEPLOYMENT` | `gpt-4o` | The **chat model deployment** name (not the model name). |

**Variables** (tab: _Variables_) — non-sensitive config:

| Name | Default | Notes |
|------|---------|-------|
| `AZURE_OPENAI_API_VERSION` | `2024-10-21` | Optional; omit to use the default. |

Also enable PR creation once: **Settings -> Actions -> General -> Workflow permissions ->**
"Read and write permissions" + "Allow GitHub Actions to create and approve pull requests".

> **Manual runs fail if secrets are missing.** There is no cron schedule on these workflows —
> Cursor (Option C) is the scheduled publisher. Preflight exits with an error when
> `AZURE_OPENAI_API_KEY` is unset so a manual run never looks like a green no-op.

For the **Azure Automation runbooks**, the same values live in **Key Vault** instead
(`aoai-api-key`, plus the `gh-pat-blog` GitHub PAT) with endpoint/deployment as Automation
variables — see Option B.

### Health direct-publish (Cursor primary)

The Cursor Health automation **commits the briefing + `health/index.json` straight to
`main`** every morning. That avoids a merge backlog. Azure stays on a review PR. The
Actions Health workflow still opens a draft PR when used as a manual fallback (so you can
review before merging if you ran it by hand).

---

## Option A — GitHub Actions (manual fallback)

Two workflows, same shape — each runs its generator, then opens a **draft PR**. They are
**`workflow_dispatch` only** (no cron) so they do not compete with Cursor. Add the
[secrets & variables](#secrets--variables-one-set-powers-everything) once if you want this
fallback.

| Workflow | Generator | Cadence | Output |
|----------|-----------|---------|--------|
| **Publish Azure Blog Post** (`publish-azure-post.yml`) | `generate_azure_post.py` | manual | `_posts/YYYY-MM-DD-<slug>.md` |
| **Publish Health Briefing** (`publish-health-briefing.yml`) | `generate_health_briefing.py` | manual | `health/briefings/YYYY-MM-DD.json` + `health/index.json` |

**Run manually:** Actions tab → pick the workflow → **Run workflow**. The Azure one takes an
optional category/topic; the Health one takes an optional date (blank = today, UTC).

**Local test (no model / no secrets):**

```bash
pip install -r automation/scripts/requirements.txt

# Azure post
python automation/scripts/generate_azure_post.py --dry-run        # writes a stub post
bundle exec jekyll build                                          # confirm it builds
git checkout -- _posts automation/azure-memories.md               # discard the stub
rm -f _posts/*-dry-run-sample-post.md

# Health briefing
python automation/scripts/generate_health_briefing.py --dry-run   # writes a stub briefing + index entry
bundle exec jekyll build                                          # confirm it builds
git checkout -- health/index.json                                 # discard the manifest change
rm -f health/briefings/$(date +%F).json                           # discard the stub briefing
```

---

## Option B — Azure Automation runbook (Azure-native)

`runbooks/Publish-AzureBlogPost.ps1` and `runbooks/Publish-HealthBriefing.ps1` generate their
content and open a PR via the GitHub API. Both share the same Automation setup.

**Setup**

1. **Automation account** with a **system-assigned managed identity**; import Az modules
   `Az.Accounts` and `Az.KeyVault`.
2. **Key Vault** secrets (grant the identity *get* on secrets):
   - `gh-pat-blog` — fine-grained GitHub PAT scoped to this repo with
     **Contents: read/write** and **Pull requests: read/write**.
   - `aoai-api-key` — Azure OpenAI key.
3. **Automation variables:** `KeyVaultName`, `AoaiEndpoint`, `AoaiDeployment`
   (owner/repo default to `j00x/apremote.github.io`).
4. Import each `.ps1` as a **PowerShell runbook**, publish it, and attach a **schedule**
   (weekly for the Azure post, daily for the Health briefing).

---

## Option C — Cursor Agent Automation (recommended for the research)

Run each automation as a **Cursor Agent Automation** (a scheduled cloud agent). **Why this is
the primary path:** both agents' #1 rule is *"only cite real sources you actually found; verify
URLs resolve; never fabricate."* A bare Azure OpenAI chat-completion (Options A/B) has **no web
access**, so it can only produce citations from training data. A Cursor cloud agent has
**internet + browser access** and **built-in git**, so it can research, verify links, write the
files, and publish.

**Setup (in Cursor, not in this repo):**

1. Create an automation via the **Agents window**, **`cursor.com/automations`**, or the
   **`/automate`** skill (prefills in `cursor-automation-prefills/`).
2. **Trigger:** Scheduled — daily for Health (`0 10 * * *`), weekly for Azure (`0 13 * * 1`).
3. **Repository:** scope it to **`j00x/apremote.github.io`**, base branch **`main`**. (Scheduled
   automations default to *no repository* — you must attach one.)
4. **Prompt:** paste the matching block from `automation/cursor-agent-prompts.md`.
   - **Health:** commit briefing + index straight to `main` (no review PR).
   - **Azure:** open a review PR; merge when ready → Pages auto-deploys.

**Trade-offs vs. Options A/B**

| | Option A/B (Actions / runbook + Azure OpenAI) | Option C (Cursor Agent Automation) |
|---|---|---|
| Source research | no web access — fabrication risk | live web + browser, verifies URLs |
| Config lives in repo | workflow YAML / `.ps1` committed | defined in the Cursor UI only |
| Secrets to manage | Azure OpenAI (+ PAT for runbook) | none (uses your Cursor account) |
| Publish path | draft PR (manual merge) | Health → `main`; Azure → review PR |
| Cost | Azure OpenAI tokens / Actions minutes | Cursor cloud-agent usage (Max Mode) |

**Gotchas:** scheduled runs are best-effort (never early, may be slightly late) and run in Max
Mode (per-run billing). If your team enforces a network allowlist, allowlist the research
domains. These agents ingest untrusted web content and auto-run commands — the repo holds no
secrets (good), and you may want to keep automation "Memories" off/curated to avoid poisoning.

> Keep Options A/B as a no-Cursor manual fallback (workflow_dispatch / runbook). Do not re-enable
> their cron schedules while Option C is the primary publisher.
