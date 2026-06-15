<!--
Sync Impact Report
- Version change: placeholder → 1.0.0
- Modified principles: placeholder template → clean code, simple user experience, responsive design, minimal dependencies, forbidden tests
- Added sections: Technology Constraints, Development Workflow
- Removed placeholders and template guidance
- Templates updated: .specify/templates/plan-template.md ✅, .specify/templates/spec-template.md ✅, .specify/templates/tasks-template.md ✅
- Follow-up TODOs: none
-->

# Project Constitution

## Core Principles

### I. Clean Code
Every code path must be easy to read, maintain, and reason about. Components and pages must avoid unnecessary complexity, use clear naming, keep behavior explicit, and prefer straightforward implementation over cleverness.

### II. Simple User Experience
The application must prioritize a frictionless, intuitive user flow. UI and interactions should be easy to understand, minimize choices, and make the core task obvious without extra explanation.

### III. Responsive Design
The interface must adapt gracefully across screen sizes and device types. Layouts, typography, and controls must work on mobile, tablet, and desktop with touch-friendly spacing and fast visual response.

### IV. Minimal Dependency Footprint
Only the versions of Next.js, React, and Tailwind declared in `package.json` may be used. No additional runtime frameworks, UI libraries, or non-essential dependencies are permitted unless explicitly approved by amendment.

### V. Forbidden Tests (NON-NEGOTIABLE)
Any form of unit, integration, or end-to-end testing is strictly prohibited. This rule supersedes all other guidance; no test files, test frameworks, or test execution steps are allowed in the repository.

## Technology Constraints
The project must build and run with the exact package versions declared in `package.json` for Next.js, React, and Tailwind. Dependency additions are limited to necessary build/runtime support for those packages only.

## Development Workflow
Development must focus on clean implementation, manual validation, and code review. No testing artifacts or verification gates based on automated tests may be introduced. Code reviews must confirm compliance with these principles before merging.

## Governance
This constitution supersedes other workflow guidance for this repository. Amendments require a documented rationale, a version update, and a review step that verifies the new rule does not contradict the prohibitions already established.

- All pull requests MUST include a compliance summary explaining how the changes preserve clean code, simple UX, responsive design, minimal dependencies, and the no-tests mandate.
- Any proposed dependency addition MUST reference the exact package version from `package.json` and be approved by amendment.
- No automated testing rule changes may be made without a formal constitution amendment.

**Version**: 1.0.0 | **Ratified**: 2026-06-15 | **Last Amended**: 2026-06-15
