# Host Compatibility

This skill is intentionally host-neutral. The workflow depends on capabilities, not on specific tool names. Use this file when porting the skill, when a tool is unavailable, or when adapting commands to a host.

## Capability mapping

| Capability | What the skill needs | Codex | Claude Code | Hermes | Generic fallback |
|------------|----------------------|-------|-------------|--------|------------------|
| Fetch a URL as Markdown | Read a page for ingest | fetch tool or `curl` | `WebFetch` | `web_extract` | `curl`, `wget`, or ask the user to paste |
| Extract PDF text | Read a paper for ingest | PDF tool or Python library | `Read` on PDF where supported | PDF extraction tool | `pdftotext`, or ask for text/Markdown |
| Read a local file | Read sources and wiki pages | shell, read tool | `Read` | `read_file` | shell `cat` / `Get-Content` |
| Write a file | Create raw, simple, teaching, session pages | shell, apply patch | `Write` | `write_file` | shell redirection or editor |
| List files | Inventory the wiki | `rg --files`, `find` | `Glob` | `search_files` | `find`, `Get-ChildItem` |
| Search file contents | Query and lint | `rg` | `Grep` | `search_files` | `grep`, `Select-String` |
| Ask one structured question | Diagnostic and mastery checks | normal chat | `AskUserQuestion` | structured question tool | one question per message |
| Run a command | Hashing, opening a browser | shell | `Bash` | `terminal` | any shell |
| Open a browser | Show roadmap or visuals | `open` / `start` | `open` | `terminal` | give the user the file path |
| Generate an image | Optional visual aid | `image_gen` | image tool | image model | skip and use HTML/SVG |

## Degradation rules

Never fail a session because an optional capability is missing.

| Missing capability | Fallback |
|--------------------|----------|
| URL fetch | Ask the user to paste the content, save it as a file, or provide a local PDF |
| PDF extraction | Use a host PDF tool or `pdftotext`; otherwise ask the user for text, Markdown, or an accessible HTML version |
| File search | Read `index.md` and known paths directly; use the shell if available |
| Shell | Use native read/write/list tools; skip content hashing if no hash tool exists |
| Structured questions | Ask one question at a time in chat; do not dump a questionnaire |
| Browser | Write the HTML file and give the user its path |
| Image generation | Use an HTML/SVG diagram, an Excalidraw scene, or no visual |

If a *required* capability is missing and cannot be replaced, stop and explain what the user must provide. Do not invent a substitute that silently changes the workflow.

## Hashing sources

Use whichever command is available:

```bash
sha256sum file.md
shasum -a 256 file.md
openssl dgst -sha256 file.md
```

```powershell
Get-FileHash -Algorithm SHA256 file.md
```

```text
No hash command: skip deduplication and record "hash unavailable" in the log.
```

Hash the source body only, excluding the YAML frontmatter. If the host exposes a content hash from the fetch tool, prefer it but record that it is tool-provided.

## Opening generated pages

```bash
open roadmap.html          # macOS
xdg-open roadmap.html      # Linux
```

```powershell
Start-Process roadmap.html # Windows
```

If no browser-open capability exists, print the absolute path and let the user open it. Do not start a web server for local HTML.

## Command aliases

The slash commands are conveniences, not requirements. Map them to the host's invocation style:

| Intent | Slash alias | Codex | Claude Code | Natural language |
|--------|-------------|-------|-------------|------------------|
| Ingest | `/wiki ingest <url>` | `$sigma-with-wiki` then state the URL | `/sigma-with-wiki` then state the URL | "Add this URL to my wiki" |
| Study | `/study <topic>` | `$sigma-with-wiki` then "teach me ..." | `/sigma-with-wiki` then "teach me ..." | "Teach me ..." |
| Resume | `/study <topic> --resume` | state "resume ..." | state "resume ..." | "Continue where we stopped" |

When the user invokes the skill without a command, infer the intent from the request. If the intent is ambiguous between ingest and study, ask one short question.

## Typical installation locations

| Host | Location | Notes |
|------|----------|-------|
| Codex | `$CODEX_HOME/skills/sigma-with-wiki/` or `~/.codex/skills/sigma-with-wiki/` | Discovered from `SKILL.md` |
| Claude Code | `~/.claude/skills/sigma-with-wiki/` | Agents Skills layout |
| Hermes | `~/.hermes/skills/sigma-with-wiki/` | Original target |
| Generic | any directory the host scans for `SKILL.md` | Keep the folder name equal to the skill name |

Do not create host-specific metadata files unless the host requires them. The canonical interface is `SKILL.md` plus its frontmatter.

## Portability checklist

- [ ] `name` is lowercase-hyphen and matches the folder name.
- [ ] `description` states what the skill does and when to use it.
- [ ] The body names capabilities, not host-specific tools.
- [ ] Optional tools have a documented fallback.
- [ ] All links are relative and resolve inside the skill folder.
- [ ] No output path assumes a specific home directory.
- [ ] The skill works with natural-language invocation alone.
