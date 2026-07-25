# copilot-in-action
GitHub Copilot in GitHub Actions


## Option A: Copilot CLI in Actions
- full manual control: `npm install -g @github/copilot`
- no default security guardrails / moderation

**Resources**:
- https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli-in-actions
- https://docs.github.com/en/copilot/concepts/agents/copilot-cli/copilot-cli-in-github-actions

## Option B: GitHub Agent Workflows
- write a `.md` workflow file -> `gh aw compile` -> auto-generated workflow `.yml`
- GitHub's opinionated security guardrails
- Action / context bloat?
- Immature documentation
- Better sandboxed then regular actions? Or just in/output moderation?

**Resources**:
- https://github.com/github/gh-aw/blob/main/docs/src/content/docs/setup/creating-workflows.mdx
