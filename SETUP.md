# Setup Guide

How to set up this knowledge base on a new machine.

## Prerequisites

- **Git** — for version control
- **Claude Code** — primary interface for interacting with the wiki
  ```bash
  npm install -g @anthropic-ai/claude-code
  ```

## Install

### 1. Clone the repo

```bash
# in your home folder, otherwise remember to edit the paths in the commands folder
git clone <your-repo-url> brain-dump
cd brain-dump
```

### 2. Install qmd (local markdown search engine)

qmd provides hybrid BM25/vector search over markdown files. Used by Claude to search the wiki at scale.

```bash
# Via npm/bun
npm install -g @tobilu/qmd
# or: bun install -g @tobilu/qmd

# Or via Homebrew
brew install tobi/tap/qmd

# More options: https://github.com/tobi/qmd
```

Set up the collections and index:

```bash
cd brain-dump
qmd collection add wiki --name wiki
qmd collection add raw --name raw
qmd update
qmd embed   # First run downloads ~2GB of models (embedding, reranking, query expansion)
```

The `qmd embed` step will automatically download three models from Hugging Face on first run:
- **Embedding model** — embeddinggemma-300M
- **Reranking model** — Qwen3-Reranker-0.6B
- **Query expansion model** — qmd-query-expansion-1.7B

These are cached in `~/.cache/qmd/` and only downloaded once.

Verify it works:

```bash
qmd query "test"
```

### 3. Optional: Web article clipper

For saving web articles as markdown into `raw/articles/`:

```bash
# Option A: readable (Node.js CLI)
npm install -g readable

# Usage: save an article as markdown
readable "https://example.com/article" > raw/articles/article-title.md

# Option B: Obsidian Web Clipper (browser extension)
# Install from: https://obsidian.md/clipper
# Configure to save to raw/articles/
```

### 4. Install the global wiki command

This creates a Claude Code slash command (`/nguyen_wiki`) that lets you query the knowledge base from any project.

```bash
mkdir -p ~/.claude/commands
cp commands/nguyen_wiki.md ~/.claude/commands/nguyen_wiki.md
```

Then from any Claude Code session:

```
/nguyen_wiki bullet hell dodge mechanics
/nguyen_wiki what do I know about caching strategies
```

### 5. Optional: Obsidian (wiki browser)

Obsidian provides a nice read-only browsing experience — graph view, tag filtering, and instant link-following across wiki pages.

1. Install from https://obsidian.md
2. Open vault → select the `brain-dump` directory as the vault root
3. **Critical:** Go to Settings → Files & Links → disable **"Use `[[Wikilinks]]`"**. This repo uses standard markdown links and the two formats are incompatible.

> **Note:** Use Obsidian for browsing, not editing. Claude maintains page consistency, cross-references, index, and log — edits made directly in Obsidian bypass those workflows.

### 6. Optional: VS Code / Cursor extensions

These improve the experience of browsing the wiki:

- **Markdown All in One** — keyboard shortcuts, TOC, auto-preview
- **Markdown Links** — clickable links between markdown files

## Usage

Open Claude Code in the brain-dump directory:

```bash
cd brain-dump
claude
```

### Core commands

```
# Ingest a source
"ingest raw/articles/my-article.md"

# Ask a question
"what do I know about caching strategies?"

# Health check
"lint the wiki"

# Search (when wiki is large)
"search the wiki for database indexing"
```

### Adding sources

Drop files into the appropriate `raw/` subdirectory:

| Source type     | Directory         |
|-----------------|-------------------|
| Web articles    | `raw/articles/`   |
| Code files      | `raw/code/`       |
| Technical docs  | `raw/docs/`       |
| PDF files       | `raw/pdfs/`       |
| Images          | `raw/images/`     |

Then ask Claude to ingest them.

## Backup

This is a git repo. Commit and push regularly:

```bash
git add -A && git commit -m "update wiki"
git push
```
