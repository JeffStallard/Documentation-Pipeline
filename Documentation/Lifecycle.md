# Shared documentation lifecycle

Use this baseline for independently published documentation projects. Project pipeline documents specify product-specific sources, authoring locations, checks, deployment, and approval requirements.

## Plan and author

Track each content change in a GitHub issue and the applicable project board. Identify the audience, task or information need, source material, and acceptance criteria. Develop and review content on the permanent `content` branch; the `main` branch contains approved production sources. Keep `content` synchronized with `main` without deleting or rewriting its history.

Write accurate, concise, task-oriented content. Use consistent terminology and clear headings. Use accessible, meaningful visuals when they communicate more effectively than text; verify captions, labels, and alternative text. Validate technical claims against available authoritative sources and record unresolved discrepancies. AI-assisted content requires human editorial review. These repositories are public, including their staging branches: never commit confidential or unauthorized material.

## Review and validate

The calling repository runs the common Documentation Quality Assurance workflow on its configured events. Common QA consists of:

- Vale using Microsoft style rules, with project-specific configuration.
- Lychee checking HTTP/HTTPS links, with project-specific source scope and exclusions.
- Markdownlint checking source conventions, with project-specific configuration.
- A consolidated Actions summary and downloadable report, with individual artifacts retained for 30 days.
- A permanent project-specific QA review issue. Eligible runs append the full report with revision and run identifiers and reopen the issue. External-fork PRs do not post.

A project may enable additional topic or visual checks. QA findings are advisory and do not establish correctness or successful publication. Investigate missing reports or execution failures. Review the report for the current revision, fix relevant findings, record editorial decisions, and manually close the permanent QA log to acknowledge outstanding reports.

Review accuracy, clarity, accessibility, intellectual property permissions, source traceability, navigation and links. Confirm the project's separate required build or deployment validation passes. Open a pull request from `content` to `main`; retain project-specific branch protections and approval requirements.

## Publish, verify, maintain

Merge reviewed changes using a standard merge commit. Keep the `content` branch. The project's independent publishing workflow deploys approved sources. Verify the live result, navigation, visual assets, and applicable integrations against the deployed revision. Record defects and validation results in issues; correct them on `content` and repeat the lifecycle.

Maintain source and revision traceability, issue, commit and pull request history, and the persistent QA log. Update obsolete topics when sources or products change. A successful automated build or QA report is not a substitute for human review.

## Change the shared pipeline

Changes to shared workflow behavior or this baseline are reviewed independently of consumer content. Each project pins the reusable workflow to a specific commit. Test upgrades one project at a time, verifying QA artifacts, review-log entries, and project builds before publishing. Preserve project-specific configuration, publishing, and governance; never weaken required checks simply to adopt a shared workflow.
