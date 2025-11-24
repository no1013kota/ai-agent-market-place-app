# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> Think carefully and implement the most concise solution that changes as little code as possible.

## Project Overview

This is the Claude Code Project Management (CCPM) system - a comprehensive workflow framework that transforms PRDs into shipped code through structured phases: brainstorming → documentation → planning → execution → tracking. The system uses GitHub Issues as the database for team collaboration and enables parallel AI agent execution.

## Core Architecture

### Directory Structure
```
ccpm/
├── commands/pm/        # Project management commands (/pm:* slash commands)
├── scripts/pm/         # Bash implementations of PM commands
├── agents/             # Specialized agent definitions for parallel work
├── epics/              # Local workspace for active development (git-ignored)
├── prds/               # Product Requirements Documents
├── rules/              # System rules and patterns
└── context/            # Project-wide context preservation
```

### Command System
All `/pm:*` commands follow this pattern:
- Command definition in `ccpm/commands/pm/{command}.md`
- Bash implementation in `ccpm/scripts/pm/{command}.sh`
- Uses `ccpm/ccpm.config` for GitHub repository configuration

## Essential Commands

### Project Management Workflow
```bash
# Initialize CCPM system
/pm:init

# Create Product Requirements Document
/pm:prd-new <feature-name>

# Convert PRD to implementation epic
/pm:prd-parse <feature-name>

# Break epic into tasks and sync to GitHub
/pm:epic-oneshot <feature-name>

# Start work on specific issue
/pm:issue-start <issue-number>

# Check what to work on next
/pm:next

# Overall project status
/pm:status
```

### Context Management
```bash
# Create project context
/context:create

# Update context with new information
/context:update

# Prime context before major work
/context:prime
```

## Key Development Patterns

### 1. Spec-Driven Development
- Every feature starts with a detailed PRD in `ccpm/prds/`
- PRDs are transformed into technical epics with clear implementation plans
- No code is written without tracing back to a specification

### 2. Parallel Execution Architecture
- Issues can be decomposed into parallel work streams
- Multiple AI agents work simultaneously in the same worktree
- Uses `parallel-worker` agent to coordinate sub-agents
- Each stream works on different files to avoid conflicts

### 3. GitHub Integration
- Local work syncs to GitHub Issues using `gh` CLI
- Uses `gh-sub-issue` extension for parent-child issue relationships
- Issues maintain audit trail of all decisions and progress
- Labels organize work: `epic:{name}`, `task:{name}`

### 4. Context Preservation
- Project context stored in `ccpm/context/`
- Each epic maintains its own workspace in `ccpm/epics/{name}/`
- Agents read context automatically before starting work
- Progress updates maintain continuity across sessions

## Agent Coordination Rules

### When to Use Specialized Agents
- **parallel-worker**: For issues with multiple independent work streams
- **file-analyzer**: For understanding complex file structures
- **test-runner**: For comprehensive testing workflows
- **code-analyzer**: For deep codebase analysis

### Agent Spawning Pattern
```bash
# Issue analysis determines parallelizable streams
/pm:issue-analyze 1234

# Spawn parallel worker for complex issues
/pm:issue-start 1234  # Uses parallel-worker if analysis shows parallel work
```

## File Operations Standards

### Path Standards
- Always use absolute paths in script operations
- Follow `ccpm/scripts/path-tools-README.md` for path handling
- Use `ccpm/scripts/check-path-standards.sh` to validate

### Frontmatter Operations
- All `.md` files use YAML frontmatter for metadata
- Use patterns from `ccpm/rules/frontmatter-operations.md`
- Strip frontmatter when reading content for processing

### Git Worktree Management
- Parallel work uses separate worktrees in `../epic-{name}/`
- Follow `ccpm/rules/worktree-operations.md` for setup
- Clean worktrees after epic completion

## Error Handling Philosophy

### Fail Fast Principle
- Check only essential prerequisites
- Trust system components (git, gh CLI) usually work
- Provide exact solutions when failures occur

### Standard Error Format
```
❌ {What failed}: {Exact solution}
```

### Success Reporting
```
✅ {Action} complete
  - {Key result 1}
  - {Key result 2}
Next: {Single suggested action}
```

## Testing Approach

Since no standard test framework was found, follow these patterns:
- Check for existing test files before adding new ones
- Use project's existing testing conventions if any
- For CCPM commands, test through script execution
- Validate system integrity with `/pm:validate`

## GitHub Operations

### Authentication
- System assumes `gh` CLI is authenticated
- Only check auth on actual operation failure
- Use `gh auth login` if authentication fails

### Issue Management
- Create issues with proper labels and relationships
- Use `gh-sub-issue` extension for parent-child links
- Maintain issue state as project state source of truth

## Important Notes

- **No package.json found**: This is a bash-based system, not Node.js
- **Context is critical**: Always read epic and task context before work
- **Parallel execution**: Multiple agents can work simultaneously without conflicts
- **Traceability**: Every code change must trace to issue → epic → PRD
- **Local-first**: Work locally, sync to GitHub explicitly

## Standard Validations

Before major operations:
1. Verify `ccpm/` directory exists
2. Check git repository is initialized (warn if not)
3. Confirm GitHub repository access for sync operations
4. Read existing context from `ccpm/context/` and relevant epic files

The system is designed to transform product ideas into shipped code through structured phases while maintaining full traceability and enabling team collaboration through GitHub.