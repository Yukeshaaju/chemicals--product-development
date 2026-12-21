# Drops Chemicals | Product Development & Commercialization

A central product innovation system for Drops Chemicals, covering the complete lifecycle from market opportunity to launch and post-launch improvement.

**Repository:** chemicals--product-development  
**Company:** Drops Chemicals  
**Tagline:** RELIABLE PARTNER SERVING EXCELLENCE.

## Categories
- Industrial Chemicals
- Water Treatment Chemicals
- Food Grade Chemicals
- Agro Chemicals
- Hygiene & Homecare
- Specialty Chemicals
- Detergent & Soap Chemicals
- Cosmetic & Personal Care

## Product lifecycle
Idea → Market Research → Feasibility → Supplier & Sample Evaluation → Technical / Quality Validation → Compliance Review → Costing & Pricing → Packaging → Marketing Readiness → Launch Approval → Post-launch Review.

See [docs/PRODUCT_WORKFLOW.md](docs/PRODUCT_WORKFLOW.md) and [docs/GITHUB_PROJECT_WORKFLOW.md](docs/GITHUB_PROJECT_WORKFLOW.md).

## Structure
- `products/`: product-specific development files by category
- `market-research/`: customer, market and competitor research
- `suppliers/`: supplier database and qualification
- `quality/`: specifications, COA/SDS reviews, tests and deviations
- `costing/`: cost models and pricing approvals
- `compliance/`: applicable regulatory checks
- `marketing/`: positioning, SEO and campaign assets
- `launches/`: launch plans and post-launch reviews
- `templates/`: reusable working templates
- `.github/`: issue forms, pull request template and workflow automation

## Getting started
1. Open an issue using **New Product Opportunity**.
2. Assign a product owner and create a product ID: `DC-<CATEGORY>-<YYYY>-<NNN>` (e.g. `DC-HHC-2027-001`).
3. Copy templates from `templates/` into `products/<category>/<product-id>-<slug>/`.
4. Track the work in the GitHub Project using the statuses in the workflow guide.
5. Record decisions, evidence, owners, dates and approvals.

## Governance and safety
- Keep this repository private where possible; it currently inherits the repository's GitHub visibility.
- Never commit passwords, tokens, customer personal data, confidential contracts, restricted formulations or sensitive supplier pricing.
- Keep controlled documents in approved access-controlled storage and reference them by internal document ID.
- Verify supplier claims, technical conclusions, regulatory applicability and marketing claims independently.
- Product release requires documented technical, quality, compliance, commercial and business approvals appropriate to the product and market.
- This repository is a management system, not a substitute for qualified process-safety, quality, toxicology or regulatory review.

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). Use pull requests for controlled changes and preserve revision history.