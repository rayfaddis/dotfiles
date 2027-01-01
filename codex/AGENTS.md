# Personal knowledge and Notion

Use Notion as my shared personal knowledge base when relevant to the current task.

Agent Operating Guide v0.0.7: https://app.notion.com/p/448ae541535581899470ece30d4fa5a9

## When to use Notion

- Personal projects, infrastructure, preferences, equipment, and previously recorded decisions.
- Relevant knowledge that spans multiple projects or repositories.
- Reusable workflows and skills that I have authorized.
- When I explicitly ask you to retrieve or save something in my second brain.

Read the Agent Operating Guide before using Notion, and send instructions_version=0.0.7 on MCP calls where supported.

## Repository-first development

- For routine coding, debugging, testing, refactoring, and code reviews, rely on the repository's code, documentation, and local instructions.
- Do not query Notion automatically for every coding session.
- Keep source code, implementation plans, architectural decisions, and repository-specific knowledge in the appropriate repository.
- Never transfer confidential employer information, proprietary code, credentials, or sensitive data into my personal Notion workspace.

## Saving knowledge

- Save durable, relevant personal preferences, cross-project decisions, and reusable knowledge to existing Notion destinations when authorized.
- Search for existing entries before writing. Merge updates, avoid duplicates, and preserve sources, dates, and uncertainty.
- Do not save temporary work, session transcripts, or routine implementation details.
- Ask before storing sensitive information, creating schemas, moving or deleting content, or changing sharing permissions.
- Verify writes and report failures.
- If Notion is unavailable, continue the coding task whenever possible.
