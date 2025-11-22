# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the **Claude Code repository** itself - the agentic coding tool that lives in the terminal. The repository is primarily configuration-based with no traditional build process. Instead, it consists of plugins, agents, commands, and workflows that demonstrate and extend Claude Code's capabilities.

## Architecture

### Plugin-Based System

The repository is organized around a **plugin architecture**. All functionality is delivered through plugins that follow a standard structure:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # Metadata: name, version, author, description
├── commands/                 # Slash commands (*.md files with YAML frontmatter)
├── agents/                   # Specialized agents (*.md files with YAML frontmatter)
├── hooks/                    # Pre/post action hooks (optional)
│   ├── hooks.json           # Hook configuration
│   └── script.py            # Hook implementation (can be Python)
└── README.md                # Plugin documentation
```

### Five Official Plugins

Located in `/plugins/`:

1. **agent-sdk-dev** - Development kit for Claude Agent SDK applications
2. **commit-commands** - Git workflow automation (/commit, /commit-push-pr, /clean_gone)
3. **feature-dev** - 7-phase feature development workflow with exploration, architecture, and review
4. **pr-review-toolkit** - 6 specialized code review agents (comments, tests, error handling, types, quality, simplification)
5. **security-guidance** - PreToolUse hook that warns about security patterns (command injection, XSS, unsafe code)

The marketplace definition is in `.claude-plugin/marketplace.json`.

## Development Workflow

### No Traditional Build Process

This repository does **not** use npm scripts, build commands, or compilation steps. It is purely configuration and markdown-based.

### DevContainer Setup

Development uses a DevContainer (`.devcontainer/devcontainer.json`):
- Base: Node.js image
- Installs: Claude Code (latest), Git Delta, zsh-in-docker
- VS Code extensions: Claude Code, ESLint, Prettier, GitLens
- Mounts: Bash history and `.claude` config directory as volumes
- Environment: `NODE_OPTIONS=--max-old-space-size=4096`

### GitHub Actions as Testing

The repository uses GitHub Actions workflows to demonstrate Claude Code in action:
- `.github/workflows/claude.yml` - Responds to @claude mentions in issues/PRs
- `.github/workflows/claude-dedupe-issues.yml` - Detects duplicate issues
- `.github/workflows/claude-issue-triage.yml` - Auto-labels issues
- `.github/workflows/auto-close-duplicates.yml` - Closes duplicates automatically

These workflows use `anthropics/claude-code-action@beta` and demonstrate real-world usage.

## Plugin Development Patterns

### Command Definition

Commands are markdown files with YAML frontmatter:

```yaml
---
description: Human-readable description
argument-hint: Optional arguments hint
allowed-tools: Bash(git:*), Read, Write  # Tool restrictions for security
---

Command prompt content here...
```

**Context Injection**: Use `!command` syntax to inject real-time context:
```markdown
Here's the current git status:
!git status
```

### Agent Definition

Agents are markdown files with YAML frontmatter:

```yaml
---
name: agent-name
description: What this agent does
tools: Glob, Grep, Read, Write, TodoWrite  # Available tools
model: sonnet                              # Model to use (sonnet, opus, haiku)
color: yellow                              # UI color
---

You are an expert [role] specializing in [task].

## Core Mission
[Clear mission statement]

## Analysis Approach
[Structured approach]

## Output Guidance
[Expected output format]
```

**Key Pattern**: Agents should have clear missions, structured approaches, and output guidance. See `plugins/feature-dev/agents/code-explorer.md` for an excellent example.

### Hook Implementation

Hooks execute at specific lifecycle points. Configuration in `hooks/hooks.json`:

```json
{
  "description": "Hook description",
  "hooks": {
    "PreToolUse": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 ${CLAUDE_PLUGIN_ROOT}/hooks/script.py"
          }
        ],
        "matcher": "Edit|Write|MultiEdit"  # Which tools trigger
      }
    ]
  }
}
```

Hook scripts receive JSON via stdin with `tool_name` and `tool_input`. Exit codes:
- `0`: Allow execution
- `1`: Show stderr to user, don't show to Claude
- `2`: Block tool, show stderr to Claude

See `plugins/security-guidance/hooks/` for a complete example.

## Repository Commands

This repository includes custom commands in `.claude/commands/`:

### /dedupe
Find duplicate GitHub issues using multi-agent workflow:
1. Check if issue is closed or already has duplicates comment
2. Summarize the issue
3. Launch 5 parallel search agents with diverse keywords
4. Filter false positives
5. Comment with up to 3 duplicates

Uses only `gh` CLI with restricted tool access via `allowed-tools`.

### /commit-push-pr
Commit changes, push to remote, and create a PR in one command. Located in both `.claude/commands/` and `plugins/commit-commands/`.

## Key Conventions

### Multi-Agent Workflows

Complex tasks use coordinated agents:
- **Parallel agents** for diverse searches (e.g., /dedupe launches 5 search agents)
- **Sequential agents** for phased work (e.g., /feature-dev's 7 phases)
- **Specialized agents** for focused analysis (e.g., code-explorer, code-architect, code-reviewer)

### Security-First Design

- Commands use `allowed-tools` to restrict available operations
- The security-guidance plugin provides PreToolUse warnings
- Hooks can block dangerous operations before execution

### Tool Restrictions

Commands should specify minimal required tools:
```yaml
allowed-tools: Bash(gh issue view:*), Bash(gh search:*), Bash(gh api:*)
```

This prevents commands from accessing file system or running arbitrary code unless needed.

## Marketplace System

Plugins are distributed via marketplaces:
- Schema: `https://anthropic.com/claude-code/marketplace.schema.json`
- Bundle definition: `.claude-plugin/marketplace.json`
- Categories: development, productivity, security

Teams can configure `extraKnownMarketplaces` in settings for internal plugin repositories.

## File References

When discussing code, use `file_path:line_number` format for easy navigation:
```
The code-explorer agent is defined in plugins/feature-dev/agents/code-explorer.md:1
```

## Development Philosophy

The repository demonstrates Claude Code's capabilities through self-contained examples:
- Plugins showcase the plugin system
- GitHub Actions show real-world automation
- Commands demonstrate multi-agent coordination
- Hooks illustrate lifecycle customization

When contributing plugins or commands, follow the established patterns and provide comprehensive documentation in README files.
