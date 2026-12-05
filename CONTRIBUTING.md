# Contributing a profile

Profiles for the tools you use help everyone. Good candidates: an API with a read-only rule, an MCP server limited to a few tools, or a stack such as Python or Rust that needs its package hosts.

## Add one

1. Copy the closest file in `profiles/` and name it after what it allows, e.g. `sentry-read-only.toml`.
2. Start it with a comment saying what the agent can and cannot do.
3. Keep it least-privilege: only the hosts, methods, paths and MCP tools the job needs.
4. Use the placeholder path `/Users/you/.secrets/agent.env` for file-based secrets. Never commit a real key.
5. Validate it:
   ```
   mkdir -p .stashbase/agents && cp profiles/your-profile.toml .stashbase/agents/
   stashbase agent validate --profile your-profile --profile-source directory
   rm -rf .stashbase
   ```
   A missing secrets file is expected; create a dummy one to check the rest.
6. Add a row to the table in `README.md`, add your name to Contributors, and open a pull request. We'll credit you when we share the profile.

## Ask for one

No time to write it? [Open a profile request](../../issues/new?template=profile-request.md) with the tool and what the agent should be allowed to do.

## Not sure yet?

Post a draft or a question in [Discussions](../../discussions).
