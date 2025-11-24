---
created: 2025-11-24T16:00:36Z
last_updated: 2025-11-24T16:00:36Z
version: 1.0
author: Claude Code PM System
---

# Project Structure Documentation

## Root Directory Layout

```
ai-agent-marketplace-app/
├── ccpm/                    # Core CCPM system
│   ├── agents/              # Specialized agent definitions (4 agents)
│   ├── commands/            # Slash command definitions
│   │   ├── pm/              # Project management commands (38 commands)
│   │   ├── context/         # Context management (3 commands)
│   │   └── testing/         # Test execution (2 commands)
│   ├── scripts/             # Bash implementations
│   │   └── pm/              # PM script implementations (17 scripts)
│   ├── rules/               # System rules and patterns (10 rules)
│   ├── hooks/               # Git hooks and utilities
│   ├── epics/               # Local epic workspaces (git-ignored)
│   ├── prds/                # Product Requirements Documents
│   └── context/             # Project context files
├── doc/                     # Chinese documentation
├── zh-docs/                 # Chinese documentation (duplicate)
├── README.md                # Primary project documentation
├── CLAUDE.md                # Claude Code guidance
└── Various .md files        # System documentation
```

## Key Directories

### `/ccpm/` - Core System
- **Purpose**: Contains the entire CCPM (Claude Code PM) system
- **Structure**: Modular organization by function
- **Access Pattern**: Commands reference scripts, scripts use rules

### `/ccpm/commands/` - Command Definitions
- **Pattern**: Each `.md` file defines a slash command
- **Structure**: YAML frontmatter + markdown documentation
- **Naming**: Matches command structure (e.g., `pm/init.md` → `/pm:init`)

### `/ccpm/scripts/` - Implementation Layer
- **Language**: Bash shell scripts
- **Pattern**: Mirror command structure for implementation
- **Dependencies**: Source `ccpm.config` for GitHub integration

### `/ccpm/agents/` - AI Agent Definitions
- **Purpose**: Specialized agent configurations for parallel work
- **Agents**: parallel-worker, code-analyzer, file-analyzer, test-runner
- **Format**: YAML frontmatter + prompt engineering

### `/ccpm/rules/` - System Patterns
- **Purpose**: Consistent patterns across commands
- **Key Rules**: standard-patterns, datetime, github-operations
- **Usage**: Referenced by commands for consistency

## File Naming Conventions

### Command Files
- **Pattern**: `{category}/{command-name}.md`
- **Examples**: `pm/epic-start.md`, `context/create.md`
- **Structure**: Frontmatter with `allowed-tools` + documentation

### Script Files
- **Pattern**: `{category}/{command-name}.sh`
- **Examples**: `pm/epic-start.sh`, `pm/init.sh`
- **Location**: Mirror command structure in `scripts/`

### Agent Files
- **Pattern**: `{agent-name}.md`
- **Examples**: `parallel-worker.md`, `code-analyzer.md`
- **Structure**: Agent configuration + prompt templates

## Module Organization

### Command-Script Relationship
```
ccpm/commands/pm/init.md → ccpm/scripts/pm/init.sh
ccpm/commands/context/create.md → (inline implementation)
```

### Configuration Flow
```
ccpm.config → All scripts
settings.local.json → User customization
rules/ → Command implementations
```

### Data Flow
```
PRDs → Epics → Tasks → Issues → Code
ccpm/prds/ → ccpm/epics/ → GitHub → Worktrees
```

## Integration Points

### GitHub Integration
- **Entry**: `ccpm.config` provides repository configuration
- **Commands**: All `pm:` commands that sync with GitHub
- **Dependencies**: `gh` CLI + `gh-sub-issue` extension

### Git Worktree Integration
- **Location**: `../epic-{name}/` directories
- **Purpose**: Isolated workspaces for parallel development
- **Management**: Automatic creation/cleanup through epic commands

### Context System
- **Storage**: `ccpm/context/` directory
- **Purpose**: Persistent project knowledge
- **Usage**: Referenced by agents and commands

## Architecture Patterns

### Command Pattern
1. **Definition**: Markdown file with metadata
2. **Implementation**: Corresponding bash script
3. **Execution**: Claude Code processes via allowed-tools

### Agent Orchestration
1. **Coordination**: parallel-worker manages sub-agents
2. **Isolation**: Each agent works on different files
3. **Communication**: Through git commits and file updates

### State Management
1. **Local State**: Files in `ccpm/epics/` and `ccmp/prds/`
2. **Remote State**: GitHub Issues and repositories
3. **Sync Pattern**: Explicit sync commands (not automatic)