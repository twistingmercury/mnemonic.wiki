# What is Mnemonic

Mnemonic is a shared knowledge base for your team. Your team writes down how you do things in short guides called patterns. Mnemonic stores them, and Claude Code searches them while it works.

> **Status:** Mnemonic is still in development and isn't ready for production. There are no official releases, the images are development builds, things will change and break, and the stack has no login. Read [Team setup](Team-Setup) before you share it.

## Who it's for

Teams that already use Claude Code and want everyone working from the same conventions. A solo user can use it too, to keep their own patterns in one place they can search.

## The problem

Claude Code works better with context: how your team names things, which error style you use, which deploy steps are safe. Without one shared source, that context drifts.

- Everyone builds their own agents, skills and tricks. After a while you end up with a dozen slightly different setups.
- New people start from scratch, copying whatever a teammate happens to have.
- Useful know-how lives in one person's head or one person's config.

Mnemonic gives the team one place for that knowledge, so everyone's Claude Code comes back with the same answers.

```mermaid
flowchart LR
    team["Team member or script"] -->|adds patterns| mnemonic["Mnemonic"]
    mnemonic -->|search, read only| cc["Claude Code"]
    you["You"] -->|ask| cc
```

## You stay in charge

Mnemonic never routes a request or makes decisions. Claude Code searches it when you ask for a search, or when a skill you set up does the asking. Nothing happens behind your back.

When an answer is off, the fix is in the patterns. Improve the one that should have matched, or add the one that's missing. The next search will be better.

## How Claude Code reads it

Claude Code connects to Mnemonic through MCP, a standard way for tools to plug into an AI assistant. Mnemonic gives it three read-only tools:

- `search_patterns` searches by meaning. It also adds a short list of related patterns from the graph (see below).
- `find_related_patterns` finds patterns linked to a given pattern.
- `get_pattern` returns one pattern by its ID.

For example, you can tell Claude Code "Search Mnemonic for how to wrap errors in Go." It sends the question to Mnemonic and gets back the matching sections, with the pattern name and how close each match is. Claude Code then uses them while it works on your task.

Each person adds the server to their own Claude Code once, with one command. [Team setup](Team-Setup#connecting-teammates) shows how.

Claude Code can only read. It can't add, change or delete anything in Mnemonic.

## How knowledge gets in

The REST API (a set of web addresses that accept requests) is the only way to write patterns. An admin, a script or a CI job (an automated build step) posts a pattern. Mnemonic saves it and answers `202 Accepted` right away.

Then enrichment runs in the background. It makes each marked section searchable, which usually takes a few seconds. Until it finishes, the pattern is saved but can't be searched yet.

Each section you mark for search becomes its own search result, so write sections that make sense on their own. [Writing patterns](Writing-Patterns) shows you how.

## How patterns connect

Search by meaning finds text that sounds like your question. It misses patterns that are related for other reasons.

Mnemonic also picks out concepts from each pattern, such as "error handling" or "Go". Patterns that share enough concepts get linked. For example, a `go-error-handling` pattern and an `api-error-responses` pattern use different words, but both are about error handling. They link through that shared concept, so a search for one can point you to the other.

Search by meaning on its own would miss that link. Two patterns can share no words and still both cover the same internal service or the same compliance rule. The graph is what catches those.

## What it costs

Loading a pattern and searching both call OpenAI, on the account that owns the API key. Loading also calls OpenAI to pick out the concepts. OpenAI charges for those calls, but the models Mnemonic uses are very cheap, so a team's day-to-day use is unlikely to add up to much. It isn't free, though, and the charges show up on that account's bill.

A shared server uses one key, so one account pays for the whole team. Agree on who owns that key and who watches the bill before your team starts searching.

## What it is not

- **Not a chatbot.** It doesn't answer prompts. Claude Code does that.
- **Not a model host.** It doesn't run an AI model of its own. It calls OpenAI.
- **Not an orchestrator.** It doesn't route work or decide what Claude Code does.

## Next steps

- [Quick start](Quick-Start): get Mnemonic running on one machine and search it from Claude Code.
- [Team setup](Team-Setup): set it up on a shared server for your team.
- [Writing patterns](Writing-Patterns): write patterns that search well.
