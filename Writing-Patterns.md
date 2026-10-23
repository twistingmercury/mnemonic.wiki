# Writing patterns

A pattern is a short guide that Claude Code can search. This page covers how to write one, check it, and load a folder of them. It assumes you have the plain stack from [Quick start](Quick-Start) running. That stack has no login, so anyone who can reach the API can change or delete patterns.

## What a pattern is

A pattern is one Markdown file (plain text with light formatting) about one topic. You load it into Mnemonic once. Claude Code then finds the parts that match what it's working on, and reads them.

## What makes a good pattern

- **One topic.** "Wrapping errors in Go" is a good pattern. "Our Go style" is too broad to find.
- **Sections that stand alone.** Each section you mark for search becomes one search result. It has to make sense on its own, without the rest of the file.
- **Descriptive headings.** The heading is part of the searchable text. `## Wrapping Errors` says more than `## Details`.
- **Concrete examples.** Show the code or the command. Search matches on meaning, and examples make the meaning clear.
- **Specific guidance.** "Wrap errors with `%w`" helps. "Be careful with errors" does not.

## File format

A pattern file has two parts: frontmatter and a body. The frontmatter is the metadata between two `---` lines at the top. The body is the Markdown after the second `---`.

### Frontmatter fields

| Field | Required | Rules |
| --- | --- | --- |
| `name` | yes | Kebab-case: lowercase letters, digits and hyphens, starting with a letter. Up to 128 characters. Must be unique on the server. |
| `entity_type` | yes | Kebab-case, up to 100 characters. A free label for the kind of pattern, such as `best-practice` or `cli-pattern`. |
| `language` | yes | One of the allowed languages, listed below. |
| `domain` | yes | One of the allowed domains, listed below. |
| `description` | yes for the folder loader, optional for the API | Up to 500 characters. One or two sentences. Shown in lists and used for keyword search. |
| `tags` | no | A YAML list of up to 20 items. Use specific words such as `error-handling`. A tag filter in search only returns patterns that have all the tags you ask for. |
| `version` | no | Free text, such as `Go 1.21+`. Not checked. |
| `related_patterns` | no | A YAML list of pattern names, stored as written. Not used for search. |

Some things to know about these fields:

- The folder loader (`load.sh`, below) sends only `name`, `description`, `entity_type`, `language`, `domain`, `tags` and the body. It drops `version` and `related_patterns`. Those two only reach Mnemonic if you send them to the API yourself.

### Allowed languages

These are the API's defaults. Whoever runs the server can change the list.

`agnostic`, `bash`, `c`, `cpp`, `csharp`, `cql`, `cypher`, `dart`, `delphi`, `docker`, `elixir`, `erlang`, `go`, `json`, `java`, `javascript`, `kotlin`, `lua`, `markdown`, `matlab`, `mql`, `objective-c`, `perl`, `php`, `plsql`, `powershell`, `python`, `r`, `react`, `ruby`, `rust`, `scala`, `shell`, `sql`, `swift`, `terraform`, `toml`, `tsql`, `typescript`, `visual-basic`, `yaml`, `zig`

Use `agnostic` for patterns that apply to any language.

The folder loader checks against its own copy of this list, and that copy doesn't include `terraform` yet. A `terraform` file fails the folder check, even though the API accepts it.

### Allowed domains

`api-design`, `backend`, `frontend`, `testing`, `devops`, `cli`, `data-design`, `documentation`, `data-access`, `security`, `shell-scripting`, `configuration`, `observability`, `source-management`

### The body and the search markers

Mnemonic only searches the sections that start with a marker line:

```text
[//]: pattern
```

Put the marker on its own line, directly above a heading (`##` or `###`). Blank lines between them are fine. Everything from that heading down to the next marker becomes one search result.

Some rules that catch people out:

- The marker must match exactly. No spaces around it, and the file needs LF line endings (plain Unix line breaks). A file saved with Windows CRLF line endings isn't recognized.
- Text above the first marker is stored with the pattern, but it is never searched. Put the `## Overview` there. The folder loader requires an `## Overview` section, but the API does not.
- A heading without its own marker belongs to the section above it. An `### Example` under a marker stays in that section's result. Add a marker before it if it should stand alone.
- Keep headings to 255 characters or fewer.
- The folder loader refuses a file with no marker. The API would still accept it, and search would then return the whole body as one result. Don't rely on that.

Here's a small complete file:

````markdown
---
name: go-error-handling
entity_type: best-practice
language: go
domain: backend
description: How to wrap and inspect errors in Go with fmt.Errorf and %w.
tags:
  - go
  - errors
---

# Go Error Handling

## Overview

Go returns errors as values. This pattern shows how to add context when an
error moves up the call stack, and how callers check what went wrong.

[//]: pattern
## Wrapping Errors with fmt.Errorf

Use `fmt.Errorf` with `%w` to add context and keep the original error.

```go
if err != nil {
    return fmt.Errorf("load config: %w", err)
}
```

[//]: pattern
## Checking Wrapped Errors

Callers use `errors.Is` and `errors.As` to look through the wrapped chain.

```go
if errors.Is(err, fs.ErrNotExist) {
    // handle a missing file
}
```
````

## Check your files

The [mnemonic-patterns](https://github.com/twistingmercury/mnemonic-patterns) repo has a validator. It checks the required fields, the allowed values, the marker and the `## Overview` section. It doesn't talk to the server. You need `jq` and mikefarah's `yq` (version 4).

```bash
git clone https://github.com/twistingmercury/mnemonic-patterns.git
cd mnemonic-patterns
make validate
```

That checks the repo's own `patterns/` folder. To check your own folder, run `bash install/validate.sh --dir /path/to/your/patterns`.

## Load a file or a folder

The folder loader needs `curl`, `jq` and mikefarah's `yq` (version 4). From the mnemonic-patterns repo, load its `patterns/` folder:

```bash
make load
```

This sends the patterns to `http://localhost:8080`. To send them to another server, set `MNEMONIC_BASE_URL`:

```bash
MNEMONIC_BASE_URL=http://mnemonic-server.example.com:8080 make load
```

To load your own folder, skip `make` and run the loader directly:

```bash
bash install/load.sh --dir /path/to/your/patterns
```

The loader takes folders only. To load one file, put it in an empty folder and point `--dir` at that folder.

A few rules of the loader:

- It validates the whole folder first. One bad file stops the whole load, so nothing is loaded. Run `make validate` to find the bad file.
- Files named `README.md` are skipped. Subfolders are included.
- If a pattern with the same name already exists, the loader skips it and leaves the stored copy alone. Editing a file does not update Mnemonic. See [updating a pattern](#update-a-pattern).
- Names must be unique across the folder. If two files share a name, the second one is skipped.
- Running it again is safe. Patterns that already exist are skipped.

## After loading

Loading returns right away, but the pattern isn't searchable yet. Mnemonic makes an embedding (a numeric fingerprint of the text's meaning) for each marked section. That's what lets search match by meaning. Each section starts as `pending`, then becomes `enriched`, or `failed` if something went wrong. Search only returns sections that are `enriched`.

Check the status of your patterns. The list shows 20 by default and up to 100 per call. Use `next_cursor` to get more:

```bash
curl -s 'localhost:8080/v1/api/patterns?limit=100' | jq '.data[] | {name, enrichment_status}'
```

If a pattern shows `failed`, see [Wait for enrichment](Quick-Start#wait-for-enrichment).

## Update a pattern

Updates go through the API, by pattern ID. Find the ID from the name:

```bash
curl -s 'localhost:8080/v1/api/patterns?limit=100' \
  | jq -r '.data[] | select(.name == "go-error-handling") | .id'
```

Write the full pattern to a JSON file (a plain-text data format), in the same shape as the create request in [Quick start](Quick-Start#load-a-test-pattern). Send every field, not only the ones you changed. `content` is the Markdown body, as a JSON string. Then send it:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X PUT localhost:8080/v1/api/patterns/PATTERN_ID \
  -H 'Content-Type: application/json' \
  -d @go-error-handling.json
```

A `204` means it worked. Keep these in mind:

- A PUT replaces the whole pattern. Optional fields you leave out are cleared.
- Every update re-enriches the pattern. Its status goes back to `pending`, and search won't return it until the sections are `enriched` again.
- Renaming a pattern to a name another pattern already uses returns `409`.

If your files are the source of truth (the copy you trust most), deleting the pattern and running `make load` again is simpler. See the next section.

## Delete a pattern

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X DELETE localhost:8080/v1/api/patterns/PATTERN_ID
```

A `204` means it worked. The pattern and its sections are removed, and search stops returning them.

Deleting through the API doesn't delete the file. The next `make load` loads it again. To remove it for good, delete the file too.
