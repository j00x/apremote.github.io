# Memories — Azure Blog Agent

> Long-term memory for the Azure blog automation. **Read this at the start of every run.**
> It holds the audience, the post-type rotation, the topic backlog, the voice, and the rules
> learned over time. When something durable changes (a new preference, a published topic, a
> correction), update the relevant section here so future runs stay consistent.

_Last updated: 2026-12-28_

## Who this is for

- **Author / publisher:** Adam Pratt — Cloud Architect, DevOps Engineer, Developer.
- **Audience:** practitioners — cloud/DevOps engineers and architects who want practical,
  runnable Azure guidance.
- **Implication for voice:** senior-engineer, practical, lightly conversational, opinionated
  but honest about trade-offs. No marketing tone, no buzzword soup.

## Mission

Publish a focused **Azure** article on a **weekly** cadence — alternating **how-to
walkthroughs** and **lessons-learned** pieces — to the site's Azure section.

- **Live section:** https://blog.apnet-remote.net/azure/
- **How it's published:** the weekly Cursor automation opens a **review pull request**
  (the post plus this file). Merging to `main` deploys. Do not push the post straight
  to `main`. Full steps in `automation/azure-blog-agent.md`.

## Cadence & rotation

- Target **one post per week**, on Monday.
- The dated backlog below is the schedule. Alternate `how-to` and `lessons-learned`.

## Topic backlog (one post per week)

Each line is the post for that **Monday**. Take the dated item for the current week
(UTC). If that week already shipped, take the next unshipped Monday. Do not skip ahead,
and do not write a second post in the same week. Move the line to the running log when
the review PR is open.

The latest shipped post is `lessons-learned` (2026-12-07), so the queue starts with
`how-to` and then alternates.

Unmerged drafts from earlier Mondays (posts exist on branches; review PRs were never
opened, so they are not on `main`):
- **2026-12-14** — how-to hub-and-spoke on `azure/hub-spoke-azure-firewall`
- **2026-12-21** — lessons-learned Container Apps on `azure/container-apps-from-app-service-2026-12-21`
  (duplicate unused branch: `azure/hub-spoke-bicep-2026-12-21`)

- **2026-12-14** — how-to: Hub-and-spoke networking with Bicep (Azure Firewall + peering)
- **2026-12-21** — lessons-learned: Migrating to Azure Container Apps from App Service
- **2027-01-04** — lessons-learned: What changed moving to Azure Distributed SQL (DSQL)
- **2027-01-11** — how-to: Workload identity federation for GitHub Actions → Azure (no stored secrets)
- **2027-01-18** — lessons-learned: Private endpoint DNS that still resolved to the public IP
- **2027-01-25** — how-to: Private endpoints + Private DNS for PaaS (Storage / Key Vault)
- **2027-02-01** — lessons-learned: Key Vault access policies to RBAC — what broke for existing apps
- **2027-02-08** — how-to: Cost guardrails — budgets, anomaly alerts, and tag policies
- **2027-02-15** — lessons-learned: Policy exemptions that outlived the incident they were for
- **2027-02-22** — how-to: Network Security Perimeter — Storage and Key Vault, Transition mode then Enforced
- **2027-03-01** — lessons-learned: Forcing private-endpoint traffic through Azure Firewall (UDR + app rules)
- **2027-03-08** — how-to: Deployment stacks so a platform team can update and delete what Bicep created
- **2027-03-15** — lessons-learned: Cutting a workload over from service endpoints to private endpoints
- **2027-03-22** — how-to: AKS workload identity so a pod reads Key Vault with no secret
- **2027-03-29** — lessons-learned: Subscription vending — what was safe to automate and what stayed manual
- **2027-04-05** — how-to: Azure DNS Private Resolver in the hub for private-endpoint names
- **2027-04-12** — lessons-learned: Diagnostic settings that kept billing a deleted Log Analytics workspace
- **2027-04-19** — how-to: Pin an Azure Verified Module instead of copying another hand-rolled Bicep file
- **2027-04-26** — lessons-learned: User-assigned vs system-assigned managed identity on a shared platform
- **2027-05-03** — how-to: NAT Gateway for spoke egress when the hub firewall is the wrong path
- **2027-05-10** — lessons-learned: A management-group policy that denied the platform subscription itself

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
- Post URL: `/azure/YYYY/MM/DD/<slug>/`.
- Full schema + publishing steps (incl. running from Azure via the GitHub Contents API):
  `automation/azure-blog-agent.md`.

## Running log (append shipped posts here)

- **2026-12-28** — `how-to`: "Azure Policy as Code: Ship Guardrails Through Pull Requests"
  (`_posts/2026-12-28-azure-policy-as-code-pipeline.md`). Review PR could not be opened
  (GitHub App `createPullRequest` 403). Branch: `azure/policy-as-code-pipeline-2026-12-28`.
- **2026-12-07** — `lessons-learned`: "Lessons Learned: Landing Zone Management Groups That Survive Reorgs"
  (`_posts/2026-12-07-landing-zone-management-groups-survive-reorgs.md`).
- **2026-06-20** — `how-to`: "Azure Landing Zones: A Pragmatic Quickstart"
  (`_posts/2026-06-20-azure-landing-zones-quickstart.md`).
- **2026-06-13** — `lessons-learned`: "Scaling Bicep Modules Without the Pain"
  (`_posts/2026-06-13-lessons-learned-bicep-modules.md`).
<!-- Append each new post: date — category: "title" (filename). Keeps topics from repeating. -->
