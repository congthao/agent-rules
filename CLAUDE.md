# CLAUDE.md — Agent Rules Repository

This file provides context for AI assistants working on the `agent-rules` repository.

## Project Overview

A curated collection of reusable rules, commands, and reference documentation for AI coding assistants (Claude Code and Cursor). The repository provides actionable workflows (slash commands), code quality tools, automation helpers, and technology-specific knowledge bases in a unified `.mdc` format that works across both platforms.

**License:** MIT (Copyright 2025 Peter Steinberger)

## Repository Structure

```
agent-rules/
├── CLAUDE.md                          # This file — AI assistant context
├── README.md                          # Main documentation and usage guide
├── LICENSE                            # MIT License
├── install-project-rules.sh           # Installs project rules into ~/.claude/CLAUDE.md
├── tweak-claude.sh                    # Interactive MCP and rules configuration tool
│
├── project-rules/                     # Slash commands for AI assistants (22 .mdc files)
│   ├── commit.mdc                     # Conventional commit with emojis
│   ├── commit-fast.mdc               # Auto-select first commit suggestion
│   ├── bug-fix.mdc                   # Bug-fixing workflow (issue to PR)
│   ├── add-to-changelog.mdc          # Keep a Changelog format updates
│   ├── pr-review.mdc                 # Multi-role PR review checklist
│   ├── analyze-issue.mdc             # GitHub issue analysis and spec
│   ├── implement-task.mdc            # Methodical task implementation
│   ├── check.mdc                     # Cross-language code quality checks
│   ├── clean.mdc                     # Fix formatting and linting issues
│   ├── code-analysis.mdc             # Advanced multi-faceted analysis
│   ├── five.mdc                      # Five Whys root cause analysis
│   ├── create-docs.mdc               # Comprehensive documentation generation
│   ├── update-docs.mdc               # Update existing documentation
│   ├── mermaid.mdc                   # Mermaid diagram generation
│   ├── context-prime.mdc             # Load project context comprehensively
│   ├── create-command.mdc            # Guide for creating new commands
│   ├── continuous-improvement.mdc    # Systematic rule improvement approach
│   ├── cursor-rules-meta-guide.mdc   # Guidelines for Cursor rule creation
│   ├── modern-swift.mdc              # Modern SwiftUI architecture patterns
│   ├── mcp-inspector-debugging.mdc   # Debugging MCP servers with Inspector
│   ├── safari-automation.mdc         # Safari browser automation
│   └── screenshot-automation.mdc     # AppleScript screenshot patterns
│
├── docs/                              # Reference documentation (~1.2 MB)
│   ├── swift-observable.mdc           # ObservableObject to @Observable migration
│   ├── swift-observation.mdc          # Swift Observation framework docs
│   ├── swift-testing-api.mdc          # Swift Testing framework API reference
│   ├── swift-testing-playbook.mdc     # Swift Testing migration guide
│   ├── swift-argument-parser.mdc      # Swift Argument Parser docs
│   ├── swift6-migration.mdc           # Swift 6 concurrency migration guide
│   ├── swiftui.md                     # SwiftUI framework documentation
│   ├── swiftdata.md                   # SwiftData framework documentation
│   ├── modern-swift.md               # Modern Swift architecture practices
│   ├── mcp-best-practices.mdc        # MCP server best practices
│   └── mcp-releasing.mdc             # Releasing MCP servers as NPM packages
│
└── global-rules/                      # Global ~/.claude/CLAUDE.md rules and scripts
    ├── github-issue-creation.mdc      # Well-structured GitHub issue creation
    ├── mcp-peekaboo-setup.mdc         # Peekaboo vision MCP server setup
    ├── mcp-sync-rule.md               # MCP sync documentation
    ├── mcp-sync.sh                    # Sync MCP configs across apps
    ├── setup-mcps.sh                  # MCP setup helper script
    ├── steipete-mcps.md               # Comprehensive MCP server config guide
    └── terminal-title-wrapper.zsh     # Dynamic terminal titles (cly wrapper)
```

## File Format: `.mdc` (Markdown with Configuration)

The repository uses `.mdc` files as a unified format compatible with both Cursor and Claude Code:

- **Cursor** reads the YAML frontmatter (`description`, `globs`, `alwaysApply`) for rule configuration
- **Claude Code** reads the markdown content, ignoring any frontmatter
- Some files in this repository have frontmatter stripped already and are plain markdown

When creating or editing `.mdc` files, preserve this dual compatibility.

## Key Directories Explained

### `project-rules/`
Actionable slash commands invoked via `/command-name` in Claude Code. Each file defines a complete workflow (e.g., `/commit` runs pre-commit checks, analyzes changes, generates conventional commit messages). These are user-facing commands that AI assistants execute.

### `docs/`
Large reference documentation files (some 100-300 KB). These are knowledge bases — not commands — that AI assistants reference when working with specific technologies (primarily Swift/SwiftUI and MCP development).

### `global-rules/`
Configuration intended for `~/.claude/CLAUDE.md` (global, cross-project). Includes MCP server setup guides, shell utilities, and automation scripts that apply regardless of the active project.

## Shell Scripts

| Script | Purpose |
|---|---|
| `install-project-rules.sh` | Adds an `@import` of `project-rules/` to `~/.claude/CLAUDE.md`. Must be run from the repo root. |
| `tweak-claude.sh` | Interactive menu for adding/removing MCP servers (Peekaboo, GitHub, Firecrawl), managing project rules, and updating API keys. |
| `global-rules/mcp-sync.sh` | Synchronizes MCP server configurations across Claude Desktop, Cursor, VS Code, and Windsurf. |
| `global-rules/setup-mcps.sh` | Downloads MCP docs from GitHub and offers to install project rules. |

## Development Conventions

### Commit Style
This project uses conventional commits with emoji prefixes:
- `✨ feat:` new features
- `🐛 fix:` bug fixes
- `📝 docs:` documentation changes
- `♻️ refactor:` code restructuring
- `🎨 style:` formatting changes
- `⚡️ perf:` performance improvements
- `✅ test:` test changes

### Adding New Rules
1. Create a `.mdc` file in the appropriate directory (`project-rules/` for commands, `docs/` for reference)
2. Include a clear `# Title` and description at the top
3. Optionally include YAML frontmatter with `description`, `globs`, and `alwaysApply` fields for Cursor compatibility
4. Keep instructions actionable, generic, and reusable across projects
5. Update `README.md` to list the new file in the correct category

### Adding New Global Rules
1. Place the file in `global-rules/`
2. Update `README.md` under the Global Rules section
3. If it's a shell script, ensure it's executable and well-documented

## Build / Test / Lint

This is a documentation-only repository. There are no build steps, test suites, or linting pipelines. Validation is manual — ensure:
- Markdown renders correctly
- Shell scripts are syntactically valid (`bash -n script.sh`)
- `.mdc` frontmatter (if present) is valid YAML
- Links in README.md point to existing files

## Common Tasks

### Adding a new slash command
1. Create `project-rules/your-command.mdc`
2. Follow the structure of existing commands (title, description, usage, process steps)
3. Add it to `README.md` in the appropriate category
4. Add it to the command list in `install-project-rules.sh`

### Adding reference documentation
1. Create `docs/your-topic.mdc` (or `.md`)
2. Add it to `README.md` under the docs section
3. Keep file sizes reasonable; the largest existing files are ~300 KB

### Modifying MCP server configurations
- Edit `global-rules/steipete-mcps.md` for the canonical MCP server list
- Edit `tweak-claude.sh` to add/remove servers from the interactive menu
- Edit `global-rules/mcp-sync.sh` for cross-app synchronization logic
