---
name: pinecone-cli
description: Guide for using the Pinecone CLI (pc) to manage Pinecone resources from the terminal. The CLI supports ALL index types (standard, integrated, sparse) and all vector operations — unlike the MCP which only supports integrated indexes. Use for batch operations, vector management, backups, namespaces, CI/CD automation, and full control over Pinecone resources.
argument-hint: install | auth | index [op] | vector [op] | backup | namespace
---

# Pinecone CLI (`pc`)

Manage Pinecone from the terminal. The CLI is especially valuable for vector operations across **all index types** — something the MCP currently can't do.

## CLI vs MCP

| | CLI | MCP |
|---|---|---|
| Index types | All (standard, integrated, sparse) | Integrated only |
| Vector ops (upsert, query, fetch, update, delete) | ✅ | ❌ |
| Text search on integrated indexes | ✅ | ✅ |
| Backups, namespaces, org/project mgmt | ✅ | ❌ |
| CI/CD / scripting | ✅ | ❌ |

---

## Setup

### Install (macOS)
```bash
brew tap pinecone-io/tap
brew install --cask pinecone-io/tap/pinecone
```

Other platforms (Linux, Windows) — download from [GitHub Releases](https://github.com/pinecone-io/cli/releases).

### Authenticate

```bash
# Interactive (recommended for local dev)
pc login
pc target -o "my-org" -p "my-project"

# Service account (recommended for CI/CD)
pc auth configure --client-id "$PINECONE_CLIENT_ID" --client-secret "$PINECONE_CLIENT_SECRET"

# API key (quick testing)
pc config set-api-key $PINECONE_API_KEY
```

Check status: `pc auth status` · `pc target --show`

### Authenticate from an agent session (no key yet)

From an agent, always use `pc auth login --json`, not plain `pc login`. It works for users with no Pinecone account too. Check `pc auth status` first; if the CLI is already authenticated, skip the login.

1. Run `pc auth login --json`. It returns `{"status":"pending","url":"https://login.pinecone.io/...","session_id":...}` and starts a background listener for the localhost callback.
2. Show the URL to the user. They log in or create an account in the browser. New accounts get a free organization and a `Default` project automatically.
3. After the user says they finished, run `pc auth login --json` again. It blocks until the browser callback arrives, for up to about 5 minutes after the first call. If it returns `pending` again (expired session, or a second login round for an organization that enforces SSO), show the user the new URL and repeat.
4. Outcomes:
   - `{"status":"authenticated",...,"project_id","project_name"}`: the CLI target is set. (On CLI older than v1.1.0 with an empty `project_id`, run `pc project create --name default --target` first.)
   - `{"status":"already_authenticated",...}`: already logged in; continue.
   - `{"status":"needs_project",...,"next_command"}`: authenticated, but the organization has no project. Run `next_command`; it creates a project and sets the target.
   - `{"status":"error","code","message"}` (non-zero exit):
     - `no_org`: run `pc organization list`, then `pc target --org "ORG_NAME"`.
     - `auth_failed`: show the `message` to the user (for example, their email domain is claimed by SSO) and stop.
     - `timeout`: start over with a fresh first call.
     - `login_failed`: show the `message` to the user.

This flow needs CLI v1.1.0 or newer. If `pc version` is older, upgrade first (`brew upgrade pinecone` or the install script from the GitHub release).

The browser must be on the same machine as the agent, because the callback is to localhost. Remote or headless agents can't use this flow yet; ask the user to set `PINECONE_API_KEY` instead.

### Authenticating the CLI does not set `PINECONE_API_KEY`

`pc login` authenticates the CLI tool itself — it does **not** set `PINECONE_API_KEY` in your environment. Python scripts, Node.js SDKs, and other tools that use the Pinecone SDK need `PINECONE_API_KEY` set separately.

Once the CLI is authenticated and targeted, write a key to a gitignored `.env` file in the project root (where scripts run and Cursor's `envFile` points), without printing it. Run from the project root, which also holds the `.gitignore`.

The key goes in the project the CLI targets. Login picks an organization on its own when the user belongs to more than one, so show the target to the user and confirm it before you create the key:

```bash
pc target --show
```

To use a different project, run `pc target --org "ORG_NAME" --project "PROJECT_NAME"`.

Then run these checks. If any prints STOP, do not continue, and ask the user instead:

```bash
command -v jq >/dev/null || echo "STOP: jq not installed; ask the user to create the key"
grep -qE '^[[:space:]]*(export[[:space:]]+)?PINECONE_API_KEY[[:space:]]*=' .env 2>/dev/null && echo "STOP: .env already has PINECONE_API_KEY; ask the user"
git ls-files --error-unmatch .env >/dev/null 2>&1 && echo "STOP: .env is tracked by git, so a key written there could be committed; ask the user"
```

Only if none printed STOP:

```bash
grep -qxF '.env' .gitignore 2>/dev/null || printf '\n.env\n' >> .gitignore
if [ -s .env ] && [ -n "$(tail -c1 .env)" ]; then echo >> .env; fi
key=$(pc api-key create --name agent-sdk-key --json | jq -er '.value') && printf 'PINECONE_API_KEY=%s\n' "$key" >> .env && chmod 600 .env
```

An `export` in an agent's shell command does not persist to later commands, the MCP server, or the user's shell. Instead run scripts with `uv run --env-file .env`, from the project root. If you run a skill's bundled scripts from another directory, such as the skill's own folder, pass the full path to the project's `.env` file.

A running MCP server does not see the new key, and restarting it doesn't load `.env` by itself. Tell the user how the MCP server gets it, which depends on their MCP config:
- The config's `env` block sets `PINECONE_API_KEY` to a literal key: the user copies the key from `.env` into that value and restarts the agent. Don't read `.env` to do this yourself. The config value overrides the shell.
- The config reads `.env` directly: the user restarts the agent.
- The config reads the key from the shell, for example with `"PINECONE_API_KEY": "${PINECONE_API_KEY}"` or no `env` entry for it: the user runs `set -a; source .env; set +a` in a terminal at the project root, then starts the agent from that terminal.

Until then, use the scripts with `--env-file`.

---

## Common Commands

| Task | Command |
|---|---|
| List indexes | `pc index list` |
| Create serverless index | `pc index create -n my-index -d 1536 -m cosine -c aws -r us-east-1` |
| Index stats | `pc index stats -n my-index` |
| Upload vectors from file | `pc index vector upsert -n my-index --file ./vectors.json` |
| Query by vector | `pc index vector query -n my-index --vector '[0.1, ...]' -k 10 --include-metadata` |
| Query by vector ID | `pc index vector query -n my-index --id "doc-123" -k 10` |
| Fetch vectors by ID | `pc index vector fetch -n my-index --ids '["vec1","vec2"]'` |
| List vector IDs | `pc index vector list -n my-index` |
| Delete vectors by filter | `pc index vector delete -n my-index --filter '{"genre":"classical"}'` |
| List namespaces | `pc index namespace list -n my-index` |
| Create backup | `pc backup create -i my-index -n "my-backup"` |
| JSON output (for scripting) | Add `-j` to any command |

---

## Interesting Things You Can Do

### Query with custom vectors (not just text)
Unlike the MCP, the CLI lets you query any index with raw vector values — useful when you generate embeddings externally (OpenAI, HuggingFace, etc.):
```bash
pc index vector query -n my-index \
  --vector '[0.1, 0.2, ..., 0.9]' \
  --filter '{"source":{"$eq":"docs"}}' \
  -k 20 --include-metadata
```

### Pipe embeddings directly into queries
```bash
jq -c '.embedding' doc.json | pc index vector query -n my-index --vector - -k 10
```

### Bulk metadata update with preview
```bash
# Preview first
pc index vector update -n my-index \
  --filter '{"env":{"$eq":"staging"}}' \
  --metadata '{"env":"production"}' \
  --dry-run

# Apply
pc index vector update -n my-index \
  --filter '{"env":{"$eq":"staging"}}' \
  --metadata '{"env":"production"}'
```

### Backup and restore
```bash
# Snapshot before a migration
pc backup create -i my-index -n "pre-migration"

# Restore to a new index if something goes wrong
pc backup restore -i <backup-uuid> -n my-index-restored
```

### Automate in CI/CD
```bash
export PINECONE_CLIENT_ID="..."
export PINECONE_CLIENT_SECRET="..."
pc auth configure --client-id "$PINECONE_CLIENT_ID" --client-secret "$PINECONE_CLIENT_SECRET"
pc index vector upsert -n my-index --file ./vectors.jsonl --batch-size 1000
```

### Script against JSON output
```bash
# Get all index names as a list
pc index list -j | jq -r '.[] | .name'

# Check if an index exists before creating
if ! pc index describe -n my-index -j 2>/dev/null | jq -e '.name' > /dev/null; then
  pc index create -n my-index -d 1536 -m cosine -c aws -r us-east-1
fi
```

---

## Reference Files

- [Full command reference](references/command-reference.md) — all commands with flags and examples
- [Troubleshooting & best practices](references/troubleshooting.md)

## Documentation

- [CLI Quickstart](https://docs.pinecone.io/reference/cli/quickstart)
- [Command Reference](https://docs.pinecone.io/reference/cli/command-reference)
- [Authentication](https://docs.pinecone.io/reference/cli/authentication)
- [Target Context](https://docs.pinecone.io/reference/cli/target-context)
- [GitHub Releases](https://github.com/pinecone-io/cli/releases)
