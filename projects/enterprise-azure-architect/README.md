# Enterprise Azure Architect — Phase 1 & 2 prototype

A **read-only, browser-based architecture advisor** for SriramaTech's enterprise automation portfolio.

## Included
- Three selectable scenarios: new enterprise, existing Azure expansion, secure application deployment.
- Editable inputs for industry, region, user volume, availability, workload, classification, environments, connectivity and budget approach.
- Requirements-driven recommendations for platform landing zones, networking, identity, security, workload architecture, monitoring, resilience and cost.
- Implementation phases, assumptions, links to Microsoft Learn, downloadable text report and print option.
- Responsive, self-contained `index.html`. No account, API key, database or Azure subscription needed.

## Run
Open `index.html` in a modern browser. Choose a scenario, edit requirements, and select **Generate Architecture**.

## Publish
Upload the entire `projects/enterprise-azure-architect/` folder to the published root of your GitHub Pages repository. The project will be available at `https://sriramatech.com/projects/enterprise-azure-architect/` if that custom domain serves the repository root. Add a link to it from the main portfolio homepage after testing.

## What it is not
This first version is a **rule-based interactive prototype**, not an AI model or a deployer. It does not access Azure, validate live region availability, produce Terraform/Bicep files, estimate live costs or guarantee compliance. Those capabilities are later milestones. Do not present the recommendations as approved production designs.

## Microsoft references
- https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/
- https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-areas
- https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-principles

## Next milestones
1. Detailed architecture diagrams and service selection trade-offs.
2. Validated Terraform/Bicep starter generation with tests and security checks.
3. AI-backed natural-language requirements analysis through a secured backend, with explicit human approval for changes.

## Phase 3: Architecture and automation starter

The page now includes an **Automation & architecture starter** panel. Choose a prefix and Terraform/Bicep, then select **Generate starter files** to download a scenario-region-specific starter file, audit-only policy and validation checklist. The static `automation/` directory also contains sample files. The generated files are deliberately small and do not deploy complete platform landing zones or applications.

The architecture diagram was generated with Microsoft Copilot.
