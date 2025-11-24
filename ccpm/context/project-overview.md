---
created: 2025-11-24T16:00:36Z
last_updated: 2025-11-24T16:00:36Z
version: 1.0
author: Claude Code PM System
---

# Project Overview

## System Summary

**Claude Code Project Management (CCPM)** is a battle-tested workflow system that transforms product ideas into shipped code through structured phases, parallel AI agent execution, and GitHub Issues integration. The system prevents context loss, enables team collaboration, and maintains full traceability from requirements to production.

## Feature Catalog

### Phase 1: Product Planning

#### PRD Management
- **PRD Creation** (`/pm:prd-new`): Guided brainstorming to comprehensive requirements
- **PRD Editing** (`/pm:prd-edit`): Modify existing product requirements
- **PRD Listing** (`/pm:prd-list`): View all product requirement documents
- **PRD Status** (`/pm:prd-status`): Track implementation status of requirements

#### Requirements to Implementation
- **PRD Parsing** (`/pm:prd-parse`): Transform PRD into technical implementation plan
- **Epic Creation**: Generate architectural decisions and technical approach

### Phase 2: Implementation Planning

#### Epic Management  
- **Epic Decomposition** (`/pm:epic-decompose`): Break epics into actionable tasks
- **Epic Display** (`/pm:epic-show`): View epic details and task breakdown
- **Epic Listing** (`/pm:epic-list`): Browse all active epics
- **Epic Status** (`/pm:epic-status`): Check progress across all tasks
- **Epic Editing** (`/pm:epic-edit`): Modify epic details and scope
- **Epic Closure** (`/pm:epic-close`): Mark epic as complete
- **Epic Refresh** (`/pm:epic-refresh`): Update progress from task status

#### Task Management
- **Task Breakdown**: Concrete, actionable tasks with acceptance criteria
- **Effort Estimation**: Size tasks for planning and allocation
- **Parallel Flagging**: Mark tasks suitable for concurrent execution
- **Dependency Mapping**: Identify prerequisite relationships

### Phase 3: GitHub Synchronization

#### Issue Integration
- **Epic Sync** (`/pm:epic-sync`): Push epic and tasks to GitHub Issues
- **Oneshot Deploy** (`/pm:epic-oneshot`): Decompose and sync in single command
- **Bidirectional Sync** (`/pm:sync`): Full synchronization with GitHub
- **Issue Import** (`/pm:import`): Bring existing GitHub issues into system

#### Issue Management
- **Issue Display** (`/pm:issue-show`): View issue details and sub-issues
- **Issue Status** (`/pm:issue-status`): Check current issue state
- **Issue Editing** (`/pm:issue-edit`): Modify issue details
- **Issue Closure** (`/pm:issue-close`): Mark issue as complete
- **Issue Reopening** (`/pm:issue-reopen`): Reactivate closed issues

### Phase 4: Parallel Execution

#### Agent Coordination
- **Issue Analysis** (`/pm:issue-analyze`): Identify parallel work streams
- **Issue Execution** (`/pm:issue-start`): Launch specialized agents for implementation
- **Progress Sync** (`/pm:issue-sync`): Update GitHub with progress
- **Worktree Management** (`/pm:epic-start-worktree`): Create isolated development environment

#### Specialized Agents
- **parallel-worker**: Coordinates multiple sub-agents for complex issues
- **code-analyzer**: Deep codebase analysis and architecture decisions
- **file-analyzer**: Complex file structure understanding
- **test-runner**: Comprehensive testing workflow execution

### Phase 5: Progress Tracking

#### Workflow Navigation
- **Next Task** (`/pm:next`): Intelligent prioritization with epic context
- **Project Status** (`/pm:status`): Complete project dashboard
- **Standup Report** (`/pm:standup`): Daily progress summary
- **Blocked Tasks** (`/pm:blocked`): Identify dependency issues
- **In Progress** (`/pm:in-progress`): View active work streams

#### System Maintenance
- **Validation** (`/pm:validate`): Check system integrity
- **Cleanup** (`/pm:clean`): Archive completed work
- **Search** (`/pm:search`): Find content across all project files

### Context Management System

#### Context Operations
- **Context Creation** (`/context:create`): Generate comprehensive project context
- **Context Updates** (`/context:update`): Refresh context with new information  
- **Context Priming** (`/context:prime`): Load context for new work sessions

#### Context Files
- **progress.md**: Current project status and recent work
- **project-structure.md**: Directory organization and file patterns
- **tech-context.md**: Dependencies, technologies, and development tools
- **system-patterns.md**: Architecture patterns and design decisions
- **product-context.md**: User requirements and core functionality
- **project-brief.md**: Project scope, goals, and objectives
- **project-overview.md**: Feature catalog and system capabilities
- **project-vision.md**: Long-term vision and strategic direction
- **project-style-guide.md**: Coding standards and conventions

### Testing Integration

#### Test Execution
- **Test Priming** (`/testing:prime`): Prepare comprehensive test context
- **Test Running** (`/testing:run`): Execute project test suite
- **Reference Updates** (`/pm:test-reference-update`): Maintain test documentation

## Current System State

### Implementation Status
- **Core Commands**: 38 project management commands implemented
- **Agent System**: 4 specialized agents for different work types
- **Rules Engine**: 10 rule sets for consistent patterns
- **Context System**: Comprehensive project knowledge preservation
- **GitHub Integration**: Full bidirectional synchronization capability

### Integration Points

#### GitHub Ecosystem
- **GitHub Issues**: Primary database for team collaboration
- **GitHub CLI**: Command-line integration for all operations
- **gh-sub-issue Extension**: Parent-child issue relationships
- **GitHub Projects**: Optional visualization layer

#### Development Tools
- **Claude Code**: Primary AI development interface
- **Git**: Version control and change tracking
- **Bash**: System integration and script execution
- **Markdown**: Documentation and configuration format

#### File System Integration
- **Local Workspace**: `ccpm/epics/` for active development
- **Context Storage**: `ccpm/context/` for persistent knowledge
- **PRD Archive**: `ccpm/prds/` for requirement documents
- **Rule Library**: `ccmp/rules/` for system patterns

### Operational Capabilities

#### Team Collaboration
- **Real-time Progress**: GitHub Issues provide live status updates
- **Human-AI Handoffs**: Seamless transitions between human and AI work
- **Transparent Audit Trail**: Complete history in GitHub issue comments
- **Multiple AI Agents**: Coordinated parallel development

#### Quality Assurance
- **Spec-Driven Development**: Every code change traces to requirements
- **Architectural Consistency**: Rules engine ensures pattern compliance
- **Context Preservation**: No knowledge loss between sessions
- **Traceability**: PRD → Epic → Task → Issue → Code → Commit

#### Performance Optimization
- **Local-First Operations**: Fast commands with controlled sync
- **Parallel Execution**: Multiple agents working simultaneously
- **Context Isolation**: Prevent main thread pollution
- **Intelligent Prioritization**: Always know the next most important task

## Integration Architecture

### Data Flow
```
PRDs (ccpm/prds/) → Epics (ccpm/epics/) → GitHub Issues → Code Repository
```

### Command Flow  
```
Claude Code → Command Definition → Script Implementation → System Integration
```

### Agent Flow
```
Main Thread → parallel-worker → Specialized Sub-agents → Consolidated Results
```

### Context Flow
```
Project Context → Epic Context → Agent Context → Work Output → Context Updates
```

## Success Metrics

### Proven Results
- **89% less time** lost to context switching
- **5-8 parallel tasks** vs 1 previously
- **75% reduction** in bug rates  
- **Up to 3x faster** feature delivery

### System Reliability
- **100% context preservation** between sessions
- **Zero file conflicts** in parallel execution
- **Perfect sync accuracy** with GitHub Issues
- **Graceful error recovery** for all common failure modes