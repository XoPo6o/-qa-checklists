# QA Checklists & Test Documentation

A reusable QA knowledge base for **web, mobile, and API testing**. This repository demonstrates how I structure test coverage, document defects, track execution, and make release-readiness decisions.

> A checklist describes what should be tested. A test result records what was actually tested. These are not interchangeable.

## Quick navigation

### Project example
**[PoPoPo3 Salon — project QA pack](projects/popopo3-salon/README.md)**

- [Functional checklist](projects/popopo3-salon/checklist.md)
- [Execution results](projects/popopo3-salon/test-results.md)
- [Bug reports](projects/popopo3-salon/bugs.md)

### Reusable templates
- [Web testing checklist](templates/web-checklist-template.md)
- [Mobile testing checklist](templates/mobile-checklist-template.md)
- [API testing checklist](templates/api-checklist-template.md)

### QA standards
- [Severity vs. priority](standards/severity-priority.md)
- [Test execution statuses](standards/test-statuses.md)
- [Release criteria](standards/release-criteria.md)

## Repository structure

```text
.
├── templates/
│   ├── web-checklist-template.md
│   ├── mobile-checklist-template.md
│   └── api-checklist-template.md
├── projects/
│   └── popopo3-salon/
│       ├── README.md
│       ├── checklist.md
│       ├── test-results.md
│       └── bugs.md
└── standards/
    ├── severity-priority.md
    ├── test-statuses.md
    └── release-criteria.md
```

## How I use the repository

1. Create a folder under `projects/` for each project.
2. Select the relevant web, mobile, or API template.
3. Add project-specific scenarios, boundaries, and acceptance criteria.
4. Execute the checks and record the actual result.
5. Link defects to reproducible steps and supporting evidence.
6. Apply the shared severity, priority, and release criteria.

## Test status discipline

| Status | Meaning |
|---|---|
| **Not Run** | The scenario has not been executed. |
| **Pass** | It was executed and the actual result matched the expected result. |
| **Fail** | It was executed and the actual result differed from the expected result. |
| **Blocked** | An external dependency or environment issue prevents execution. |
| **Not Applicable** | The scenario does not apply; the reason is documented. |

## Quality principles

- Keep expected and actual results explicit.
- Make bug reports reproducible and actionable.
- Separate severity (impact) from priority (urgency).
- Do not convert unexecuted checks into passing results.
- Record blockers and evidence instead of hiding incomplete coverage.

## Portfolio

This repository is part of my QA portfolio:

- [Main QA portfolio](https://github.com/XoPo6o/qa-testing-portfolio)
- [Python / Pytest / Playwright automation](https://github.com/XoPo6o/PytestNeemo)
- [All GitHub repositories](https://github.com/XoPo6o?tab=repositories)
