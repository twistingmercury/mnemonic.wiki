# Quick start

Not sure Mnemonic fits your team yet? Read [What is Mnemonic](What-Is-Mnemonic) first.

This gets Mnemonic running on one machine, ready to search from Claude Code. Setting up a shared server? Read [Team setup](Team-Setup) next.

> **Warning:** This stack has no login. Anyone who can reach ports 8080 and 8081 can read patterns, and anyone who can reach the API can add, change and delete them. Keep it on your own machine, or on a private network or VPN. Never on the open internet.

## What you need

- Docker, with Docker Compose v2 (Compose is the tool that starts several containers together). Check with `docker compose version`.
- Git, `curl` and `jq` (command-line tools for web requests and reading JSON).
- An OpenAI API key. Every pattern you load and every search calls OpenAI on this key's account. The models are very cheap, but it isn't free.
- Claude Code, on the same machine.

## Get the files

```bash
git clone https://github.com/twistingmercury/mnemonic.git
cd mnemonic/deploy
```

You only need `docker-compose.noauth.yaml` from this folder.

## Start the stack

Set your key in the terminal you'll start the stack from, then start it:

```bash
export MNEMONIC_OPENAI_API_KEY="sk-your-key-here"
docker compose -f docker-compose.noauth.yaml up -d --wait
```

Use your own key in place of `sk-your-key-here`. If the variable isn't set, Compose stops and tells you which one is missing. The same goes for every other `docker compose` command on this stack (`down`, `ps`, `logs`), so export the key in each new terminal you run them from.

The first start downloads the images from GitHub's container registry (ghcr.io), where Docker images are stored. They're public development builds (`latest-dev`), so expect them to change often. `--wait` returns once everything is healthy.

This stack and the one with login both use ports 8080 and 8081, so stop one before you start the other.

## Check health

```bash
curl -s localhost:8080/health | jq .
```

The output reports PostgreSQL, Neo4j, RabbitMQ and the OpenAI embedding model. If something isn't healthy, see [troubleshooting](Team-Setup#troubleshooting).

To see which version you're running:

```bash
curl -s localhost:8080/version
```

## Load a test pattern

A pattern is a guide that Claude Code can search. Send this one:

````bash
curl -s -X POST localhost:8080/v1/api/patterns \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "go-error-handling",
    "description": "Best practices for error handling in Go",
    "entity_type": "best-practice",
    "language": "go",
    "domain": "backend",
    "tags": ["go", "errors", "best-practices"],
    "content": "# Go Error Handling\n\n## Overview\n\nThis pattern covers Go error handling best practices.\n\n[//]: pattern\n\n## Wrapping Errors\n\nUse fmt.Errorf with %w to wrap errors and preserve the error chain.\n\n```go\nif err != nil {\n    return fmt.Errorf(\"failed to connect: %w\", err)\n}\n```\n\nThis allows callers to use errors.Is and errors.As for inspection."
  }'
````

The API answers `202 Accepted`, which means it saved the pattern and will add the search data in the background. The `[//]: pattern` lines mark the sections that get searched. To write your own, see [Writing patterns](Writing-Patterns).

## Wait for enrichment

Enrichment is the step that makes each section searchable by meaning. To check on it:

```bash
curl -s localhost:8080/v1/api/patterns | jq '.data[].enrichment_status'
```

Wait until it shows `"enriched"`. A test pattern takes a few seconds. If it shows `"failed"`, get the reason, replacing `PATTERN_ID` with the `id` of the pattern:

```bash
curl -s localhost:8080/v1/api/patterns/PATTERN_ID | jq .enrichment_error
```

The enricher (the worker that does enrichment) retries on its own, so some failures clear up. A wrong key does not clear up on its own.

## Connect Claude Code

Claude Code talks to Mnemonic through MCP, a standard for connecting tools. Add the server:

```bash
claude mcp add --transport http mnemonic http://localhost:8081/mcp
```

This adds Mnemonic for the current project only. Check it with `claude mcp list`. `mnemonic` should show as connected. If Claude Code was already open, start a new session.

To share Mnemonic with a team, see [connecting teammates](Team-Setup#connecting-teammates).

## Try a search

In Claude Code, ask for something close to the test pattern:

> Search Mnemonic for how to wrap errors in Go.

Claude Code should search Mnemonic and return the go-error-handling pattern. You can also search from the terminal:

```bash
curl -s -G localhost:8080/v1/api/patterns/search \
  --data-urlencode "q=wrapping errors in Go" \
  -d limit=5 \
  -d threshold=0.7 | jq '.results[] | {pattern_name, similarity}'
```

Searches call OpenAI too, just like loading a pattern. It's a tiny charge each time.

## Stop the stack

```bash
docker compose -f docker-compose.noauth.yaml down
```

This keeps your patterns. To delete them, see [stop, start and restart](Team-Setup#stop-start-and-restart).
