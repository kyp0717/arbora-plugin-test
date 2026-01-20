# Arbora Plugin Test Repository

This repository is used for testing the Arbora MCP plugin.

## Purpose

- Test Arbora plugin functionality (draft creation, task management, etc.)
- Validate MCP tool integration with Claude Code
- Debug and troubleshoot plugin issues

## Arbora Plugin

The Arbora plugin provides project management capabilities through MCP:
- Projects, domains, and drafts hierarchy
- Draft templates: MATRIX (feature/issue), TEMPORAL (spike), SPATIAL (document), FLAT (chore), ATOMIC (notice)
- Task tracking with phases and scopes

## Tests Performed

### Tool Discovery
- `discover` - Listed all available Arbora tools grouped by resource

### Project & Domain
- `project_get` - Retrieved all existing projects
- `domain_get` - Retrieved domains for arbora-plugin project

### Draft Creation (FLAT template)
- `draft_preview` - Previewed chore draft structure before creation
- `draft_flat_create` - Created "Plugin Test Draft" with 3 initial tasks
- `draft_get` with `tree=true` - Retrieved draft with full task hierarchy

### Draft Creation (MATRIX template)
- `draft_preview` - Previewed issue draft with phases/scopes/tasks
- Validated phase_type constraints (issue requires: discover, investigate, resolve, verify)
- Preview correctly rejected invalid phase_types (design, build, test)

### Task Management
- `task_add` - Added "task 4" to existing draft
- `task_add` - Added "task 5 ddd" to existing draft

### Test Draft Reference
- **Draft ID:** `e68788c1-d7d2-4fc2-a385-268406edf83e`
- **Project:** arbora-plugin
- **Type:** chore (FLAT template)
