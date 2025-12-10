# Jules Demo

## Project Overview
Jules Demo is an experimentation ground for exploring product ideas centered around guided workflows and interactive demos. The repository will eventually host reference implementations, reusable UI patterns, and supporting services that help teams prototype customer journeys quickly. Even in its early state, this README acts as the source of truth for what we are building and how contributors can get involved.

## Purpose
- Validate concepts for concierge-style onboarding experiences.
- Provide a safe place to iterate on demo flows before they move into production environments.
- Capture learnings and best practices that can be reused across future projects.

## Target Users
1. **Product Designers** who want to showcase narrative-driven experiences.
2. **Solutions Engineers** who need configurable demos for client pitches.
3. **Developers** experimenting with tooling that accelerates proof-of-concept delivery.

## Guiding Principles
- **Clarity over completeness:** We document assumptions and keep the experience understandable even if features are unfinished.
- **Lightweight tooling:** Prefer simple, dependency-light solutions until the stack is finalized.
- **Iteration-friendly:** Optimize for fast feedback loops and reversible decisions.
- **Open collaboration:** Encourage contributions that improve documentation, developer experience, or demo fidelity.

## High-Level Feature Roadmap
| Phase | Focus | Example Deliverables |
| --- | --- | --- |
| **Phase 0** | Foundation | Define tech stack, create starter app, add linting/testing baseline |
| **Phase 1** | Demo Engine | Build core flow runner, step configuration schema, mock data sources |
| **Phase 2** | Extensibility | Plugin system for custom steps, analytics hooks, theming support |
| **Phase 3** | Production Hardening | Authentication, persistence, deployment scripts, observability |

Roadmap items are aspirational and will evolve as discovery progresses. Track progress via the issue board and milestone notes (to be published under `docs/roadmap.md`).

## Development Prerequisites
- Git 2.40+
- Node.js 20.x (LTS) and npm 10+
- Recommended: Docker Desktop or Podman for container-based experiments (optional for now)

> _Note:_ The stack is still forming. As services land in the repository, this list will be refined and language/runtime-specific prerequisites will be documented in `docs/development.md`.

## Local Setup (TBD but evolving)
1. **Clone the repository**
   ```bash
   git clone https://github.com/<org>/jules-demo.git
   cd jules-demo
   ```
2. **Install dependencies** (placeholder)
   ```bash
   npm install
   ```
3. **Run the dev experience**
   - Commands will be added once the application scaffold is merged.
   - For now, use `npm run lint` / `npm run test` stubs as they become available.

Updates to these instructions will live in this section. When additional services appear (API, web client, etc.), each will receive a dedicated setup document under `docs/`.

## Contribution Expectations
- Create an issue describing the change you plan to make and link relevant context.
- Keep pull requests focused and small whenever possible.
- Ensure README and any affected docs stay accurate—documentation is a first-class deliverable in this repo.
- Follow conventional commit messages (e.g., `feat: add flow schema`) until a formal standard replaces it.
- Be respectful of early-stage experimentation: prefer feature flags or draft PRs for risky changes.

Refer to `docs/contributing.md` (to be added) for coding standards, testing requirements, and review checklists.

## Additional Documentation
- All long-form docs will live under the `docs/` directory once created.
- Architectural decision records (ADRs) will be tracked in `docs/adr/`.
- Issue board and roadmap milestones: see the project board in the repository for up-to-date priorities.

## Changelog
The changelog will be maintained in this section following the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Entries will start appearing with the first functional release.
