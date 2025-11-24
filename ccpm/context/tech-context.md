---
created: 2025-11-24T16:00:36Z
last_updated: 2025-11-24T16:00:36Z
version: 1.0
author: Claude Code PM System
---

# Technical Context

## Technology Stack

### Primary Language
- **Bash Shell Scripts**: Core implementation language
- **Version**: System bash (macOS/Linux compatible)
- **Files**: 17+ shell scripts in `ccpm/scripts/`

### Documentation Format
- **Markdown**: All documentation and configuration
- **YAML Frontmatter**: Command and agent metadata
- **GitHub Flavored Markdown**: README and documentation

### Runtime Dependencies

#### Required Tools
- **bash**: Shell execution environment
- **git**: Version control (recommended but not required)
- **gh**: GitHub CLI for issue management
- **date**: System date utilities for timestamps

#### GitHub CLI Extensions
- **gh-sub-issue**: Parent-child issue relationships
- **Installation**: Automatic via `/pm:init` command

### Configuration Management

#### Configuration Files
- **ccpm.config**: GitHub repository detection and setup
- **settings.local.json**: User-specific settings
- **settings.json.example**: Template configuration

#### Environment Variables
- **CCPM_GITHUB_REPO**: Override repository detection
- **CCPM_SKIP_REPO_VALIDATION**: Skip GitHub validation
- **GH_REPO**: Exported for gh CLI usage

## Development Tools

### Command Line Interface
- **Claude Code**: Primary development interface
- **Shell**: Bash for script execution
- **Text Editor**: Any editor for markdown/script files

### Version Control
- **Git**: Optional but recommended
- **Status**: Not currently initialized
- **Recommendation**: Run `git init` for change tracking

### Testing Framework
- **Type**: Custom validation scripts
- **Location**: `ccpm/scripts/test-and-log.sh`
- **Commands**: `/testing:run`, `/testing:prime`

## Architecture Dependencies

### Command System
```bash
# Command Resolution Pattern
/pm:command → ccpm/commands/pm/command.md → ccpm/scripts/pm/command.sh
```

### Agent System
```yaml
# Agent Definition Pattern
name: agent-name
tools: [Bash, Read, Write, LS, etc.]
model: inherit
```

### GitHub Integration
```bash
# GitHub Operations Pattern
source ccpm.config → gh CLI operations → GitHub Issues API
```

## File System Requirements

### Directory Structure
- **Read Access**: All `ccpm/` subdirectories
- **Write Access**: `ccpm/context/`, `ccpm/epics/`, `ccpm/prds/`
- **Git Ignore**: `ccpm/epics/` (local workspace)

### Storage Patterns
- **Context Files**: Persistent markdown documentation
- **Epic Workspaces**: Temporary directories for active work
- **PRD Storage**: Permanent requirement documents

## Performance Considerations

### Context Management
- **Size**: Moderate - markdown files with structured content
- **Access**: Frequent reads by agents and commands
- **Optimization**: Frontmatter for quick metadata access

### Parallel Execution
- **Concurrency**: Multiple agents in separate file spaces
- **Conflict Avoidance**: File-based work separation
- **Coordination**: Git commits for communication

### GitHub API Usage
- **Rate Limits**: Managed through gh CLI
- **Authentication**: Token-based via `gh auth login`
- **Optimization**: Batch operations where possible

## Security Considerations

### Credentials
- **GitHub**: Managed by gh CLI (secure token storage)
- **Local**: No sensitive data in configuration files
- **Repository Access**: Requires write permissions for issues

### File Permissions
- **Scripts**: Executable permissions required
- **Configuration**: Read permissions sufficient
- **Workspace**: Write permissions for epic directories

## Integration Points

### External Services
- **GitHub**: Issues, repositories, authentication
- **Git**: Local version control (optional)
- **Shell**: System command execution

### Data Formats
- **Input**: Markdown with YAML frontmatter
- **Output**: GitHub Issues, git commits, markdown files
- **Configuration**: JSON and shell variables

## Development Environment

### Minimal Requirements
- **bash**: Command execution
- **Claude Code**: AI development interface
- **Text editing**: Markdown and script modification

### Recommended Setup
- **git**: Version control
- **gh CLI**: GitHub integration
- **Modern terminal**: Command line interface

### Optional Enhancements
- **GitHub Desktop**: GUI git interface
- **VSCode**: Advanced text editing
- **Markdown preview**: Documentation viewing