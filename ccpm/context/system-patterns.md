---
created: 2025-11-24T16:00:36Z
last_updated: 2025-11-24T16:00:36Z
version: 1.0
author: Claude Code PM System
---

# System Patterns and Design Decisions

## Core Design Patterns

### Command Pattern
**Implementation**: Separation of definition and execution
```
Definition: ccpm/commands/{category}/{command}.md
Implementation: ccpm/scripts/{category}/{command}.sh
Execution: Claude Code processes via allowed-tools
```

**Benefits**: 
- Clear documentation with executable implementation
- Consistent command structure across system
- Tool restrictions enforced at definition level

### Agent Orchestration Pattern
**Implementation**: Specialized agents for different work types
```
Coordinator: parallel-worker agent
Specialists: code-analyzer, file-analyzer, test-runner
Communication: File system and git commits
```

**Benefits**:
- Parallel execution without conflicts
- Context isolation prevents main thread pollution
- Specialized expertise for different task types

### State Synchronization Pattern
**Implementation**: Local-first with explicit sync
```
Local State: ccpm/prds/, ccpm/epics/
Remote State: GitHub Issues, repositories
Sync Commands: /pm:epic-sync, /pm:issue-sync
```

**Benefits**:
- Fast local operations
- Controlled remote synchronization
- Offline capability with deferred sync

## Architectural Decisions

### Bash Over Other Languages
**Decision**: Use shell scripts for core implementation
**Rationale**: 
- Direct system integration
- Simple deployment (no runtime dependencies)
- Excellent file and process management
- Native Claude Code tool compatibility

### GitHub Issues as Database
**Decision**: Use GitHub Issues instead of dedicated database
**Rationale**:
- Team collaboration built-in
- Audit trail and transparency
- No additional infrastructure
- Integration with existing workflows

### Markdown for Configuration
**Decision**: Use markdown with YAML frontmatter over JSON/YAML
**Rationale**:
- Human-readable documentation included
- Version control friendly
- Rich text for complex instructions
- YAML frontmatter for metadata

### File-Based Agent Coordination
**Decision**: Coordinate agents through file system rather than message passing
**Rationale**:
- Persistent coordination state
- Simple conflict resolution
- Git history for debugging
- No complex messaging infrastructure

## Data Flow Architecture

### PRD → Epic → Task → Issue Flow
```
1. PRD Creation: /pm:prd-new → ccpm/prds/{name}.md
2. Epic Planning: /pm:prd-parse → ccmp/epics/{name}/epic.md
3. Task Breakdown: /pm:epic-decompose → ccpm/epics/{name}/{task}.md
4. GitHub Sync: /pm:epic-sync → GitHub Issues
5. Execution: /pm:issue-start → Worktree development
```

**Pattern Benefits**:
- Full traceability from idea to code
- Progressive refinement of requirements
- Clear handoff points between phases

### Context Preservation Architecture
```
Project Context: ccpm/context/ (persistent)
Epic Context: ccpm/epics/{name}/ (session-based)
Agent Context: Inherited from project + epic
```

**Pattern Benefits**:
- No context loss between sessions
- Specialized context per work stream
- Automatic context loading for agents

## Error Handling Patterns

### Fail Fast Philosophy
**Pattern**: Check essentials, trust the rest
```bash
# Check critical prerequisites only
test -f required_file || echo "❌ Missing file: run fix-command"
# Trust that system tools work (git, gh, etc.)
# Handle failures with specific solutions
```

**Benefits**:
- Faster command execution
- Clear error messages with solutions
- Reduced false positives from over-validation

### Progressive Error Recovery
**Pattern**: Continue partial work when possible
```
1. Attempt full operation
2. If partial failure, report success + failures
3. Provide specific commands to fix failures
4. Never leave incomplete state
```

## Concurrency Patterns

### File-Based Work Separation
**Pattern**: Assign different file sets to different agents
```
Agent A: src/components/
Agent B: src/api/
Agent C: tests/
Coordination: Git commits + status files
```

**Benefits**:
- No file-level conflicts
- Parallel execution without blocking
- Simple coordination mechanism

### Git Worktree Isolation
**Pattern**: Separate worktrees for major features
```
Main Repo: Primary development
Epic Worktree: ../epic-{name}/ for feature work
Merge: Clean integration when complete
```

**Benefits**:
- Complete isolation during development
- Clean branch management
- No disruption to main development

## Configuration Patterns

### Environment-Based Configuration
**Pattern**: Multiple configuration layers
```
1. System Defaults: Built into scripts
2. Global Config: ccpm.config
3. User Override: settings.local.json
4. Environment Variables: CCPM_*
```

**Benefits**:
- Reasonable defaults out-of-box
- User customization without system modification
- Environment-specific overrides

### Convention Over Configuration
**Pattern**: Smart defaults based on project detection
```
Repository Detection: Automatic from git remote
Issue Labels: Generated from epic/task names
File Naming: Predictable patterns based on content
```

**Benefits**:
- Minimal setup required
- Consistent behavior across projects
- Easy to understand and predict

## Integration Patterns

### Tool Chain Integration
**Pattern**: Leverage existing development tools
```
Git: Version control and history
GitHub CLI: Issue and repository operations
Claude Code: AI development interface
Shell: System operations and file management
```

**Benefits**:
- No custom tooling required
- Familiar interfaces for developers
- Reliable, well-tested components

### Graceful Degradation
**Pattern**: Core functionality works even with missing components
```
Without Git: Local mode, manual sync
Without GitHub: Local planning only
Without Extensions: Fallback to basic features
```

**Benefits**:
- Flexible deployment options
- Progressive enhancement
- No hard dependencies block usage