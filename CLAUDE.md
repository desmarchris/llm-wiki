# LLM Wiki — Knowledge Base

This is a personal LLM-assisted wiki following the three-layer pattern.

## Architecture

### Layer 1: Raw Sources (`raw/`)
Immutable source documents. Never modify files here — they are the ground truth.
- `raw/assets/` — images, PDFs, diagrams
- `raw/articles/` — saved articles, web pages
- `raw/notes/` — quick captures, voice-to-text dumps
- `raw/exports/` — data exports, CSVs, API dumps

### Layer 2: The Wiki (`wiki/`)
LLM-maintained markdown pages organized by topic:
- `wiki/projects/` — project-specific knowledge
- `wiki/people/` — people pages (teammates, contacts, stakeholders)
- `wiki/concepts/` — ideas, frameworks, mental models
- `wiki/personal/` — personal notes, goals, reflections

### Layer 3: The Schema (this file)
Defines conventions, operations, and boundaries.

## Three Operations

### Ingest
Process a new source into the wiki:
1. Save the raw source to `raw/` (immutable)
2. Read and extract key information
3. Create or update relevant wiki pages
4. Add [[wikilinks]] to connect related pages
5. Update `index.md`
6. Append to `log.md`

### Query
Answer a question using the wiki:
1. Search relevant wiki pages
2. Synthesize an answer with citations to wiki pages and raw sources
3. If the answer produces valuable new knowledge, file it as a wiki page
4. Log the query in `log.md`

### Lint
Periodic health check:
1. Find contradictions between pages
2. Identify stale claims that need updating
3. Find orphan pages (no inbound links)
4. Check for missing cross-references
5. Flag gaps worth investigating
6. Log findings in `log.md`

## Conventions

### Frontmatter
Every wiki page uses YAML frontmatter:
```yaml
---
tags: [tag1, tag2]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [relative paths or URLs]
related: ["[[Page Name]]"]
---
```

### Wikilinks
Use Obsidian-style `[[wikilinks]]` for all cross-references. Use `[[Page Name|display text]]` when the display text should differ.

### Log Format
Every operation gets logged in `log.md`:
```
## [YYYY-MM-DD HH:MM] <operation> | <description>
```
Operations: `ingest`, `query`, `lint`

### Wiki Pages
- One topic per page
- Use clear, descriptive filenames (kebab-case)
- Keep pages focused — split when they grow too large
- Raw sources stay immutable; wiki pages are living documents
