# Team setup

This page is for running Mnemonic on a machine your team shares. Read [Quick start](Quick-Start) first; this page builds on its steps.

## No login: read this first

The stack in `deploy/docker-compose.noauth.yaml` has no authentication and no encryption in transit. The API (port 8080) and the MCP server (port 8081) are open to anyone who can reach them. Anyone who can reach the API can add, change and delete patterns.

Only run it where that is acceptable:

- On your own machine.
- On a private network or VPN that only your team uses.

Never run it on a machine with a public address, and never open these ports to the internet.

The repo has a second stack, `deploy/docker-compose.yaml`, that puts a gateway with login (Envoy, OPA and Keycloak) in front of the services. It is not covered on this wiki yet.

## What you need

- A machine that runs Docker comfortably. Mnemonic starts six containers, including two databases (Postgres and Neo4j). Their data lives in two Docker volumes that grow as you add patterns.
- Docker with Docker Compose v2.
- An OpenAI API key with access to `text-embedding-3-large` (embeddings) and `gpt-4o-mini` (concept extraction).

Two things to know about the key:

- Every pattern load and every search calls OpenAI on this key's account.
- The API, MCP and enricher services each get the key as an environment variable. Anyone who can run `docker inspect` on those containers can read it.

## Ports

| Port | What it is for | Used by |
| --- | --- | --- |
| 8080 | API: loading and managing patterns, plus health and version | `curl`, scripts |
| 8081 | MCP server: search | Claude Code |

The databases and the queue are not published. They stay inside Docker.

## Connecting teammates

Each person runs the Claude Code command from [Quick start](Quick-Start#connect-claude-code), with the server's address in place of `localhost`:

```bash
claude mcp add --transport http mnemonic http://mnemonic-server.example.com:8081/mcp
```

Pick one scope:

- No `-s` flag: only you, in the current project.
- `-s project`: writes a `.mcp.json` file in the project root. Commit it so the team shares the setting, and each person approves the server the first time Claude Code asks. Put the shared server's address in it, since everyone reads the same file.
- `-s user`: only you, in all your projects.

The MCP server only reads. Teammates can search, but they cannot change patterns.

## Loading patterns

Load patterns the way the [Quick start](Quick-Start#load-a-test-pattern) shows, with the server's address in place of `localhost`. Each pattern you load costs OpenAI usage.

[mnemonic-patterns](https://github.com/twistingmercury/mnemonic-patterns) has a script for loading a set of patterns in one go. It works with this stack as is. Clone it and run `make load`. You need `curl`, `jq` and [mikefarah's `yq`](https://github.com/mikefarah/yq) (version 4). It talks to `http://localhost:8080` unless you set `MNEMONIC_BASE_URL`. It is safe to run again: patterns that already exist are skipped. Each pattern loaded costs OpenAI usage.

## Checking it works

From a machine that can reach the server, run the health check from Quick start, replacing `localhost` with the server's address. Then run a search from Claude Code on a teammate's machine.

## Logs

From the `deploy` folder, follow the API log:

```bash
docker compose -f docker-compose.noauth.yaml logs -f mnemonic-api
```

The other services are `mnemonic-mcp`, `mnemonic-enricher`, `postgres`, `neo4j` and `rabbitmq`. Leave the name off to see all of them. Enrichment problems show in the enricher log.

To see which containers are running:

```bash
docker compose -f docker-compose.noauth.yaml ps
```

## Stop, start and restart

Stop the stack. This removes the containers and keeps the data:

```bash
docker compose -f docker-compose.noauth.yaml down
```

Start it again:

```bash
docker compose -f docker-compose.noauth.yaml up -d --wait
```

The data lives in two Docker volumes, `postgres_data` and `neo4j_data`. Their full names start with the project name, `mnemonic-noauth`.

| Command | Containers | Patterns |
| --- | --- | --- |
| `down` | removed | kept |
| `down -v` | removed | **deleted**, all of them, with no undo |

## Credentials

The compose file uses development defaults: the password `mnemonic_dev` for Postgres, Neo4j and RabbitMQ. Change them before you share the server beyond a trusted team. They appear in several places:

- Postgres: `POSTGRES_PASSWORD`, and `MNEMONIC_DATABASE_POSTGRES_PASSWORD` in the shared `x-service-env` block.
- Neo4j: `NEO4J_AUTH`, `MNEMONIC_DATABASE_NEO4J_PASSWORD`, and the password in the health check command.
- RabbitMQ: `RABBITMQ_DEFAULT_PASS`, and `MNEMONIC_QUEUE_RABBITMQ_PASSWORD` in `mnemonic-api` and `mnemonic-enricher`.

Pick the new passwords before the first start. TODO: test changing the passwords on a server that already has data, then write those steps here. Until then, the only tested route is `down -v` and a fresh start, which deletes the patterns.

## Troubleshooting

### Port already in use

Compose reports that a port is taken. Most often it is the other stack. Stop it, which keeps its data, then start this one:

```bash
docker compose -f docker-compose.yaml down
```

Run it from the `deploy` folder. That stack asks for its own key variable, `MNEMONIC_OPENAI_API_EMBEDDINGS_KEY`, even to stop, so if Compose complains, set it to any value (`down` does not use it). If something else holds the port, change the host number (the left side) in the file's `ports:` entry, for example `"9080:8080"` for the API. Then use `9080` in your commands and Claude Code settings.

### The key is missing

Compose stops with `set MNEMONIC_OPENAI_API_KEY`. This applies to every `docker compose` command on this stack, including `down`, `ps` and `logs`, not just `up`. Export the variable in the same terminal you run Compose from, then run the command again.

### Enrichment failed

Get the reason for the pattern, replacing `PATTERN_ID` with its `id`:

```bash
curl -s localhost:8080/v1/api/patterns/PATTERN_ID | jq .enrichment_error
```

Then check the enricher log:

```bash
docker compose -f docker-compose.noauth.yaml logs mnemonic-enricher
```

The usual causes are a wrong key or OpenAI rate limits. The enricher retries on its own, so a rate limit usually clears. A wrong key does not.

### Claude Code does not connect

1. Run `claude mcp list` and check the URL.
2. Run `docker compose -f docker-compose.noauth.yaml ps`. Every service should be running.
3. Check the MCP log: `docker compose -f docker-compose.noauth.yaml logs mnemonic-mcp`.
4. For a shared server, check that your network or VPN can reach port 8081 at all.
5. Start a new Claude Code session.

### Search returns nothing

Check that the patterns show `"enriched"`, using the command in [Quick start](Quick-Start#wait-for-enrichment). If they are still pending, wait. If they show `"failed"`, see above. For REST search, a lower `threshold` returns more results. The default is 0.7, so try 0.5.

## What is next

A Kubernetes deployment on AWS services (SQS and Neptune) is in the works. It will get its own page when it is ready.
