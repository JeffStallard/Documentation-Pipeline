# Documentation Pipeline

Shared, reusable documentation quality assurance and lifecycle standards for independently managed documentation projects.

- [Shared lifecycle and editorial governance](Documentation/Lifecycle.md)
- [Reusable QA workflow](.github/workflows/documentation-qa.yml)

## Integration

Each project keeps its own production and staging branches, source content, QA configuration, permanent review issue, build and Pages workflow, and governance settings. Its `documentation-qa.yml` calls this repository's reusable workflow at an immutable commit SHA. This protects projects from unreviewed upstream changes.

| Consumer | Scan paths | QA review log | Additional QA |
| --- | --- | --- | --- |
| [Perryville](https://github.com/JeffStallard/Perryville) | `Documentation/`, `help/` | [#18](https://github.com/JeffStallard/Perryville/issues/18) | Topic metadata, local links, images |
| [Digital Asset Management](https://github.com/JeffStallard/Digital-Asset-Management) | `Documentation/` | [#97](https://github.com/JeffStallard/Digital-Asset-Management/issues/97) | Explorer build (independent workflow) |
| [Portfolio](https://github.com/JeffStallard/Portfolio) | `portfolio-site/src/pages/`, `portfolio-site/blog/`, `Documentation/` | [#1](https://github.com/JeffStallard/Portfolio/issues/1) | Docusaurus build (independent workflow) |

The Portfolio repository publishes the professional portfolio and links to independently deployed featured projects. Each project may be updated and deployed without rebuilding the Portfolio website.

## Reusable workflow inputs

| Input | Type | Purpose |
| --- | --- | --- |
| `source-dirs` | string (JSON array) | Repository-relative directories for Vale and Markdownlint. |
| `lychee-args` | string | Link checker arguments, including project-specific globs and exceptions. |
| `qa-issue` | string | Existing permanent QA issue number in the calling repository. |
| `topic-visual-check` | boolean | Optional invocation of the calling repository's `scripts/check-documentation.py` self-test and checker. Default: false. |

The caller must grant `contents: read` and `issues: write` to the reusable-workflow job. Reports and log comments are generated in the **calling repository**, not here. Fork pull requests do not write to the permanent issue. Each caller retains its own `.vale.ini`, `.markdownlint.json`, triggers and build/deployment workflow.

## Version management

Develop changes on `content`, review them in a pull request, and merge into `main` without deleting `content`. Consumers continue using their current pinned SHA until explicitly updated on their own staging branch. Update one consumer at a time, verify all applicable QA reports and the project's build check, and publish through a pull request. To roll back, restore the previous known-good SHA or revert the caller migration commit; no history or permanent QA issue needs to be removed.
