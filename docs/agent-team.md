# Agent Team for Mona's Project Pulse

This custom agent team runs in GitHub Copilot CLI in a Codespace to plan, design, implement, and verify Mona's Project Pulse dashboard.

## Orchestrator

- **Model:** Claude Opus 5.5 (copilot)
- **Definition:** `.github/agents/orchestrator.agent.md`
- **Responsibility:** Coordinates the specialist agents, turns the Planner's implementation plan into ordered phases, assigns non-overlapping file scopes, resolves dependencies, and verifies the integrated dashboard. The Orchestrator does not implement the dashboard itself.

## Planner

- **Model:** Claude Opus 5.5 (copilot)
- **Definition:** `.github/agents/planner.agent.md`
- **Responsibility:** Researches the repository and requirements, identifies edge cases and dependencies, and creates a practical implementation plan with file assignments and validation expectations. The Planner does not write code.

## Designer

- **Model:** Gemini 3.7 Flash (copilot)
- **Definition:** `.github/agents/designer.agent.md`
- **Responsibility:** Defines the Project Pulse user experience and visual direction, including accessibility, responsive behavior, information hierarchy, status and priority treatment, project cards, and polished dashboard styling.

## Coder

- **Model:** GPT-5.5 (copilot)
- **Definition:** `.github/agents/coder.agent.md`
- **Responsibility:** Implements the assigned dashboard code and support files with clear, testable behavior. For Project Pulse, this includes the app files and, when assigned, the `.vscode/launch.json` configuration that opens `app/index.html`.

## How the team will build Project Pulse

The Orchestrator will first get an implementation plan from the Planner, then assign the Designer and Coder separate, explicit file scopes. The Designer will shape the dashboard experience and styles, while the Coder implements the HTML, CSS, data, and runnable launch configuration. The team will run dependent work sequentially and independent work in parallel only when file scopes do not overlap. Finally, the Orchestrator will verify that the app files and launch configuration work together and report validation results and the final handoff.
