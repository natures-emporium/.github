# Nature's Emporium — Engineering

Internal software systems and automation for Nature's Emporium LP.

---

## Repositories

| Repository | Purpose |
|------------|---------|
| [monorepo](https://github.com/natures-emporium/monorepo) | pnpm monorepo — NetSuite SDF packages, signs-app, and internal IT projects |

---

## Infrastructure

- **CI/CD**: GitHub Actions on self-hosted runners (Synology NAS — 4 org-level runners)
- **ERP**: NetSuite (SuiteCloud SDF, SuiteScript 2.1)
- **POS**: SMS POS, synced via n8n and NetSuite webhooks
- **WMS**: NESI — NE Systems Integration, custom suitelet-based WMS app
- **Signs**: signs-app — Docker/Express sign generator, deployed via Portainer
- **Automation**: n8n hosted internally

---

## Deployments

| Environment | Trigger | Approver |
|-------------|---------|----------|
| Sandbox | Merge to `develop` | Automatic |
| Production | Merge to `main` | @stefanoNELP |

---

## Contacts

| Area | Owner |
|------|-------|
| NetSuite / CI | @stefanoNELP |
