# Pinecone Agent Skills

Pinecone is the leading vector database for building accurate and performant AI applications at scale in production. Use it to build semantic search, retrieval augmented generation, recommendation systems, and agentic applications.

This is Pinecone's official Agent Skills library, compatible with agentic IDEs such as Cursor, GitHub Copilot, Windsurf, Gemini CLI, and more. Skills follow the [Agent Skills standard](https://agentskills.io).

---

## Installation

```bash
npx skills add pinecone-io/skills
```

Using Claude Code? Try our [official plugin](https://github.com/pinecone-io/pinecone-claude-code-plugin) instead.

---

## Skills

| Skill | Description |
|---|---|
| [`pinecone-quickstart`](skills/pinecone-quickstart/SKILL.md) | Step-by-step onboarding — create an index, upload data, and run your first search |
| [`pinecone-query`](skills/pinecone-query/SKILL.md) | Search integrated indexes using natural language text via the Pinecone MCP |
| [`pinecone-cli`](skills/pinecone-cli/SKILL.md) | Use the Pinecone CLI (`pc`) for terminal-based index and vector management across all index types |
| [`pinecone-assistant`](skills/pinecone-assistant/SKILL.md) | Create, manage, and chat with Pinecone Assistants for document Q&A with citations |
| [`pinecone-mcp`](skills/pinecone-mcp/SKILL.md) | Reference for all Pinecone MCP server tools and their parameters |
| [`pinecone-full-text-search`](skills/pinecone-full-text-search/SKILL.md) | Build a full-text-search index — schema design, safe bulk ingestion, and query construction (`text` / `query_string` / dense / sparse scoring with text-match and metadata filters) |
| [`pinecone-import`](skills/pinecone-import/SKILL.md) | Bulk-import a large dataset into a serverless index from object storage (S3 / GCS / Azure) — prepare conformant Parquet, set up a storage integration, start the async import, and poll to completion |
| [`pinecone-docs`](skills/pinecone-docs/SKILL.md) | Curated links to official Pinecone documentation, organized by topic |
| [`pinecone-n8n`](skills/pinecone-n8n/SKILL.md) | Build n8n workflows with the Pinecone Assistant node or Pinecone Vector Store node, including best practices and full workflow JSON generation |
| [`pinecone-postgres`](skills/pinecone-postgres/SKILL.md) | Set up and use pg_pinecone, Pinecone's Postgres extension, on a pgvector column; troubleshoot it, and report or upvote pg_pinecone issues |
| [`pinecone-help`](skills/pinecone-help/SKILL.md) | Overview of all skills and what you need to get started |

---

## Prerequisites

- **Pinecone account** — free at [app.pinecone.io](https://app.pinecone.io/?sessionType=signup)
- **API key** — create one in the console, then `export PINECONE_API_KEY="your-key"`. With no key yet, an agent can run `pc auth login --json`, show you the login URL, and create one (see the `cli` skill)
- **Pinecone MCP** *(optional)* — enables the `query` skill and agent-native index operations. [Setup guide](https://docs.pinecone.io/guides/operations/mcp-server#tools)
- **Pinecone CLI** *(optional)* — enables the `cli` skill. `brew install --cask pinecone-io/tap/pinecone`
- **uv** *(optional)* — runs the bundled Python scripts. [Install uv](https://docs.astral.sh/uv/getting-started/installation/)

---

## Development

Validate all skills against the Agent Skills spec:
```bash
uv run tools/check-skills.py --skills-dir skills
```

Check for broken links:
```bash
uv run tools/check-links.py --skills-dir skills
```

Check source tag conventions in scripts:
```bash
uv run tools/check-source-tags.py --dir skills
```
