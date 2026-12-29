# Agent profiles

Ready-made [Stashbase](https://stashbase.dev) profiles for coding agents like Claude Code and Codex. Each one decides what the agent can reach: files, hosts, API requests and MCP tools. Credentials stay out of the agent: it gets placeholders, and the Stashbase Agent Proxy adds the real value only to requests the profile allows.

| Profile | Allows | Blocks | Account |
|---|---|---|---|
| [protect-env](profiles/protect-env.toml) | Your project | Reading or writing `.env`, every other host | No |
| [packages-only](profiles/packages-only.toml) | npm and PyPI installs | Every other host | No |
| [github-read-only](profiles/github-read-only.toml) | `GET` on api.github.com | Any write; the token itself | No |
| [github-issues](profiles/github-issues.toml) | Opening issues in one repo, title and body only | Other repos, other fields, other requests | No |
| [stripe-read-only](profiles/stripe-read-only.toml) | Customer lookups | Refunds, charges, every other call | No |
| [linear-mcp-read-only](profiles/linear-mcp-read-only.toml) | `ListIssues`, `ListTeams` | Creating, editing or deleting issues | Free |
| [sentry-mcp-read-only](profiles/sentry-mcp-read-only.toml) | Sentry MCP: read issues, events, stack traces | Updating or resolving issues, alerts, projects | No |
| [notion-mcp-docs](profiles/notion-mcp-docs.toml) | Notion MCP: search, read, create pages | Editing, moving or deleting pages and blocks | No |
| [supermemory-simple](profiles/supermemory-simple.toml) | Supermemory's Claude Code plugin, in every space the key can reach | Reading the key, using it on other hosts, every other host | No |
| [supermemory-plugin](profiles/supermemory-plugin.toml) | Supermemory's Claude Code plugin: automatic recall and saving in one project's space | Other spaces, forgetting memories, uploads | No |
| [supermemory-mcp-one-space](profiles/supermemory-mcp-one-space.toml) | Supermemory MCP: search and add memories in one space | Other spaces, forgetting memories, uploads | No |
| [slack-post-one-channel](profiles/slack-post-one-channel.toml) | Posting `text` to one channel | Other channels, other fields, other Slack methods | No |
| [openai-api-limited](profiles/openai-api-limited.toml) | Responses, chat completions, embeddings, model list | Files, fine-tuning, batches, admin endpoints | No |
| [docker-clean-env](profiles/docker-clean-env.toml) | Your project, in a container with an empty environment | Every token in your shell, every other host | No |
| [supabase-mcp-read-only](profiles/supabase-mcp-read-only.toml) | Supabase MCP: schema, logs, advisors, read-only SQL | Migrations, writes, reading API keys | Free |
| [vercel-deployments-read-only](profiles/vercel-deployments-read-only.toml) | Reading deployments, build logs and projects | New deployments, any write, env vars | Free |
| [resend-email-allowlist](profiles/resend-email-allowlist.toml) | Sending email to listed recipients, subject and text only | Other recipients, cc/bcc, every other Resend call | Free |

Need different permissions or a tool that isn’t listed? Use the [Stashbase profile skill](https://github.com/stashbase/skills#quick-start) to create a profile from a plain-English request.

## Which Supermemory profile?

| Profile | Use it when |
|---|---|
| [supermemory-simple](profiles/supermemory-simple.toml) | You use the Claude Code plugin and just want the API key protected |
| [supermemory-plugin](profiles/supermemory-plugin.toml) | You use the plugin and want it kept to one project's space |
| [supermemory-mcp-one-space](profiles/supermemory-mcp-one-space.toml) | You want the agent to choose what gets saved, through the MCP server only |

## Use one

```bash
curl -fsSL https://stashbase.dev/cli/install.sh | bash
mkdir -p .stashbase/agents
curl -fsSL https://raw.githubusercontent.com/stashbase/agent-profiles/main/profiles/protect-env.toml \
  -o .stashbase/agents/protect-env.toml
stashbase agent run --profile protect-env -- claude
```

Each file starts with a comment saying what it allows, what it blocks, and what to replace. The profiles use Claude Code's hosts; for Codex, swap them for `chatgpt.com`, `*.chatgpt.com` and `api.openai.com` and run `-- codex`.

Before relying on a profile, check it with:

```bash
stashbase agent validate --profile protect-env
```

## Tokens already in your shell

With the native sandbox, the agent inherits your shell's environment, including tokens like `GITHUB_TOKEN` you exported in `.zshrc`. `stashbase agent validate` warns about them. Blank each one in the profile:

```toml
[config_env]
GITHUB_TOKEN = ""
```

Or run with the Docker backend (`[sandbox] backend = "docker"`), which starts with a clean environment. Best of all, stop exporting long-lived tokens from your shell.

## Contribute

Have a profile for a tool you use? Pull requests are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). Want one that doesn't exist yet? [Request it](../../issues/new?template=profile-request.md).

Not ready for a pull request? Share your profile or ask how to write one in [Discussions](../../discussions).

## Contributors

Thanks to everyone who has contributed a profile. Add yourself here in your pull request.

## Learn more

- [How profiles work](https://docs.stashbase.dev/agents/profiles)
- [Credential rules](https://docs.stashbase.dev/agents/credential-rules) and [MCP rules](https://docs.stashbase.dev/agents/mcp)
- [Why coding agents need access control](https://stashbase.dev/blog/why-coding-agents-need-access-control)

Found a profile that's wrong or missing? Open an issue.
