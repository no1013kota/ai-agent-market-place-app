---
created: 2025-11-24T16:00:36Z
last_updated: 2025-11-24T16:00:36Z
version: 1.0
author: Claude Code PM System
---

# Project Style Guide

## Code Conventions

### Bash Script Standards

#### File Organization
```bash
#!/bin/bash
# Script purpose and description
# Dependencies: list required tools

# Source configuration
source ccmp/ccmp.config

# Function definitions before main execution
function main_function() {
    # Implementation
}

# Main execution
main_function "$@"
```

#### Error Handling Patterns
```bash
# Fail fast with specific solutions
test -f required_file || {
    echo "❌ Missing file: run fix-command" >&2
    exit 1
}

# Trust system tools, handle failures gracefully
gh issue create "$@" || {
    echo "❌ GitHub CLI failed. Run: gh auth login" >&2
    exit 1
}
```

#### Output Formatting
```bash
# Success messages
echo "✅ Action complete"
echo "  - Key result 1"  
echo "  - Key result 2"
echo "Next: Single suggested action"

# Error messages  
echo "❌ What failed: Exact solution" >&2

# Progress indicators
echo "Processing... $current/$total"
```

### Markdown Documentation

#### File Structure Pattern
```markdown
---
created: YYYY-MM-DDTHH:MM:SSZ
last_updated: YYYY-MM-DDTHH:MM:SSZ
version: X.X
author: Claude Code PM System
---

# Document Title

## Purpose Statement
Brief description of what this document covers.

## Content Sections
Structured information with clear headers.

## Usage Examples
Concrete examples where applicable.
```

#### Command Documentation Format
```markdown
---
allowed-tools: Tool1, Tool2, Tool3
---

# Command Name

Brief description of command purpose.

## Usage
`/category:command-name argument`

## Description  
Detailed explanation of functionality.

## Examples
Concrete usage examples.

$ARGUMENTS
```

## Naming Conventions

### File Naming

#### Commands
- **Pattern**: `{category}/{command-name}.md`
- **Examples**: `pm/epic-start.md`, `context/create.md`
- **Rules**: Lowercase, hyphens for word separation, descriptive verbs

#### Scripts  
- **Pattern**: `{category}/{command-name}.sh`
- **Examples**: `pm/epic-start.sh`, `pm/init.sh`
- **Rules**: Mirror command structure, executable permissions

#### Context Files
- **Pattern**: `{purpose}.md`
- **Examples**: `project-overview.md`, `tech-context.md`
- **Rules**: Descriptive, grouped by function, permanent reference

### Variable Naming

#### Bash Variables
```bash
# Environment/global variables: UPPERCASE
GITHUB_REPO="owner/repo"
CCPM_GITHUB_REPO="$GITHUB_REPO"

# Local variables: lowercase
local epic_name="feature-auth"
local issue_number="1234"

# Function names: lowercase with underscores
get_github_repo() { }
validate_epic_exists() { }
```

#### Configuration Keys
```json
{
    "github_repo": "owner/repo",
    "default_labels": ["epic", "task"],
    "worktree_prefix": "epic-"
}
```

### Directory Structure

#### Hierarchical Organization
```
ccpm/
├── commands/{category}/     # Command definitions by category
├── scripts/{category}/      # Implementation scripts mirroring commands  
├── agents/                  # Agent definitions (flat structure)
├── rules/                   # System rules (flat structure)
├── context/                 # Project context files (flat structure)
├── epics/{name}/           # Epic workspaces (dynamic, git-ignored)
└── prds/                   # PRD storage (flat structure)
```

## Comment Style

### Bash Script Comments

#### Header Comments
```bash
#!/bin/bash
# Purpose: Brief description of script function
# Dependencies: gh, git, date
# Usage: script-name.sh argument1 argument2
# Author: Claude Code PM System
```

#### Function Documentation  
```bash
# Validates that an epic exists and is accessible
# Args:
#   $1 - epic name
# Returns:
#   0 on success, 1 if epic not found
# Outputs:
#   Error message to stderr if epic missing
validate_epic_exists() {
    # Implementation
}
```

#### Inline Comments
```bash  
# Check critical prerequisites only
test -f ".claude/epics/$epic_name/epic.md" || return 1

# Trust gh CLI, handle failure with specific solution  
gh issue create --title "$title" --body "$body" ||
    echo "❌ GitHub CLI failed. Run: gh auth login" >&2
```

### Markdown Comments

#### Section Purpose
```markdown  
<!-- Context: This section explains the core workflow -->
## The 5-Phase Process

<!-- Note: Keep examples concrete and actionable -->
### Examples
```

#### Maintenance Notes
```markdown
<!-- TODO: Add integration examples when GitHub Projects API is implemented -->
<!-- FIXME: Update command count when new commands are added -->
<!-- NOTE: This pattern is used consistently across all PM commands -->
```

## Documentation Patterns

### Command Documentation

#### Standard Template
1. **Purpose**: What the command does
2. **Usage**: Syntax and arguments
3. **Prerequisites**: What must exist before running
4. **Process**: Step-by-step execution flow
5. **Output**: What gets created or modified
6. **Examples**: Concrete usage scenarios
7. **Error Handling**: Common failures and solutions

#### Consistency Requirements
- All commands document `allowed-tools` in frontmatter
- Error messages follow "❌ Problem: Solution" format
- Success messages follow structured format with next steps
- Examples use realistic project names and scenarios

### Context Documentation

#### Structure Standards
1. **Frontmatter**: Created/updated timestamps, version, author
2. **Purpose Statement**: Clear description of document scope
3. **Organized Sections**: Logical flow with descriptive headers
4. **Concrete Examples**: Real examples over abstract descriptions
5. **Current State**: Actual status, not aspirational goals

#### Content Guidelines
- **Be Specific**: Concrete details over vague descriptions
- **Be Current**: Reflect actual system state, update regularly
- **Be Actionable**: Information that helps developers make decisions
- **Be Discoverable**: Clear headers and logical organization

## Quality Standards

### Code Quality

#### Bash Script Requirements
- **Error Handling**: All commands handle common failure modes
- **Input Validation**: Check prerequisites before execution
- **Output Consistency**: Standardized success/error message formats
- **Documentation**: Clear comments explaining non-obvious logic

#### Markdown Quality
- **Valid Syntax**: All markdown renders correctly
- **Consistent Formatting**: Headers, lists, code blocks follow patterns
- **Working Examples**: All code examples are executable and accurate
- **Current Information**: Regular updates to reflect system changes

### Testing Standards

#### Command Validation
- **Preflight Checks**: Validate prerequisites before execution
- **Error Testing**: Verify error messages are clear and actionable
- **Success Testing**: Confirm expected outputs are generated
- **Integration Testing**: End-to-end workflow validation

#### Documentation Testing  
- **Link Validation**: All references and links work correctly
- **Example Validation**: All code examples execute successfully
- **Consistency Checks**: Naming and patterns match across documents
- **Completeness Checks**: All commands and features documented

## Maintenance Practices

### Regular Updates

#### Version Control
- **Timestamps**: Update `last_updated` in frontmatter for all changes
- **Version Bumps**: Increment version for significant changes
- **Change Tracking**: Document what changed in commit messages

#### Content Freshness
- **Weekly**: Review and update context files
- **Monthly**: Validate all examples and commands work correctly
- **Quarterly**: Review and refactor documentation structure
- **As Needed**: Update immediately when system behavior changes

### Consistency Enforcement

#### Automated Checks
- **Path Standards**: Use `ccpm/scripts/check-path-standards.sh`
- **Frontmatter Validation**: Ensure all documents have required metadata  
- **Link Checking**: Verify internal and external references
- **Example Testing**: Automated validation of code examples

#### Review Process
- **Peer Review**: All documentation changes reviewed for clarity
- **Technical Accuracy**: Validate technical content with system testing
- **User Experience**: Ensure documentation helps developers succeed
- **Strategic Alignment**: Confirm content supports project vision and goals