# Memories — Azure Blog Agent

> Long-term memory for the Azure blog automation. **Read this at the start of every run.**
> It holds the audience, the post-type rotation, the topic backlog, the voice, and the rules
> learned over time. When something durable changes (a new preference, a published topic, a
> correction), update the relevant section here so future runs stay consistent.

_Last updated: 2026-12-07_

## Who this is for

- **Author / publisher:** Adam Pratt — Cloud Architect, DevOps Engineer, Developer.
- **Audience:** practitioners — cloud/DevOps engineers and architects who want practical,
  runnable Azure guidance.
- **Implication for voice:** senior-engineer, practical, lightly conversational, opinionated
  but honest about trade-offs. No marketing tone, no buzzword soup.

## Mission

Publish a focused **Azure** article on a **weekly** cadence — alternating **how-to
walkthroughs** and **lessons-learned** pieces — to the site's Azure section.

- **Live section:** https://learn.apnet-remote.net/apremote.github.io/azure/
- **How it's published:** the weekly Cursor automation opens a **review pull request**
  (the post plus this file). Merging to `main` deploys. Do not push the post straight
  to `main`. Full steps in `automation/azure-blog-agent.md`.

## Cadence & rotation

- Target **one post per week**.
- **Alternate** post types: `how-to` one week, `lessons-learned` the next (adjust if a topic
  clearly fits one type). Keep it varied.

## Topic backlog (edit freely)

Pull the **first unshipped** item that is not already in the running log, then move it
to the log when the PR is open. Alternate `how-to` / `lessons-learned` against the most
recent shipped post (latest shipped is `lessons-learned`, so the next post is `how-to`).

### Still queued (from the original list)

- how-to: Hub-and-spoke networking with Bicep (Azure Firewall + peering)
- lessons-learned: Migrating to Azure Container Apps from App Service
- how-to: Policy-as-code pipeline (deploy Azure Policy via GitHub Actions / Bicep)
- lessons-learned: What changed moving to Azure Distributed SQL (DSQL)
- how-to: Workload identity federation for GitHub Actions → Azure (no stored secrets)
- lessons-learned: Private endpoint DNS that still resolved to the public IP
- how-to: Private endpoints + Private DNS for PaaS (Storage / Key Vault)
- how-to: Cost guardrails — budgets, anomaly alerts, and tag policies

### Added 2026-12-07 (after the original backlog was committed)

- how-to: Network Security Perimeter — Storage and Key Vault, Transition mode then Enforced
- lessons-learned: Key Vault access policies to RBAC — what broke for existing apps
- how-to: Deployment stacks so a platform team can update and delete what Bicep created
- lessons-learned: Policy exemptions that outlived the incident they were for
- how-to: AKS workload identity so a pod reads Key Vault with no secret
- lessons-learned: Forcing private-endpoint traffic through Azure Firewall (UDR + app rules)
- how-to: Azure DNS Private Resolver in the hub for private-endpoint names
- lessons-learned: Cutting a workload over from service endpoints to private endpoints
- how-to: Pin an Azure Verified Module instead of copying another hand-rolled Bicep file
- lessons-learned: Subscription vending — what was safe to automate and what stayed manual

## Voice & style (learned preferences)

- Open by framing the concrete outcome and prerequisites.
- Use `##`/`###` headings and short sections; **bold** key terms.
- Always include **language-tagged, runnable code** (`bicep`, `bash`, `powershell`, `yaml`,
  `hcl`, etc.). Prefer Bicep and Azure CLI; show Terraform when relevant.
- Security by default: managed identity, Key Vault references, least privilege; never embed
  secrets.
- Close with a short **wrap-up / next steps**.
- ~600–1,200 words is a good range; depth over padding.

## Hard rules (do not break)

- **Code must be correct and runnable.** Real resource types, current API versions, valid CLI.
- **No secrets** in code or output. Recommend managed identity + Key Vault.
- Cite **Microsoft Learn / Azure Architecture Center** where it helps.
- Be honest about cost, limits, and trade-offs.
- **No duplicate topics** — check `_posts/` and the running log first.
- `category` front-matter must be exactly `how-to` or `lessons-learned`.

## Repo / format facts (quick reference)

- Repo `j00x/apremote.github.io` (a **project site** under the `j00x.github.io` user site).
- File to write each run: `_posts/YYYY-MM-DD-<slug>.md` (front matter + Markdown). No manifest.
- Required front matter: `title`, `category` (`how-to`|`lessons-learned`), `tags`, `summary`.
- Post URL: `/apremote.github.io/azure/YYYY/MM/DD/<slug>/`.
- Full schema + publishing steps (incl. running from Azure via the GitHub Contents API):
  `automation/azure-blog-agent.md`.

## Running log (append shipped posts here)

- **2026-12-07** — `lessons-learned`: "Lessons Learned: Landing Zone Management Groups That Survive Reorgs"
  (`_posts/2026-12-07-landing-zone-management-groups-survive-reorgs.md`).
- **2026-06-20** — `how-to`: "Azure Landing Zones: A Pragmatic Quickstart"
  (`_posts/2026-06-20-azure-landing-zones-quickstart.md`).
- **2026-06-13** — `lessons-learned`: "Scaling Bicep Modules Without the Pain"
  (`_posts/2026-06-13-lessons-learned-bicep-modules.md`).
<!-- Append each new post: date — category: "title" (filename). Keeps topics from repeating. -->
