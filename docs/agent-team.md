# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard team.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates Planner, Coder, and Designer; turns the project request into phases, assigns non-overlapping file scopes, delegates work, and verifies the integrated dashboard. It does not implement the dashboard itself. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with clear file ownership and validation expectations. | `.github/agents/planner.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Designs the dashboard experience and visual system, including accessibility, responsive behavior, information hierarchy, project cards, status badges, priority treatment, and deterministic CSS hooks. | `.github/agents/designer.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements the assigned application code and support configuration, keeping behavior structured, explicit, deterministic, testable, and consistent with repository patterns. | `.github/agents/coder.agent.md` |
