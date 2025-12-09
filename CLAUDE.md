# Claude Code Project Scaffolder

> A meta-project for generating optimal Claude Code configurations: CLAUDE.md files, subagents, skills, and slash commands for new projects.

## Project Purpose

This repository is a **template collection** and **scaffolding tool** that helps developers set up new Claude Code projects with best-practice configurations. It contains templates for CLAUDE.md files, subagent definitions, slash commands, and skills tailored to different tech stacks.

**Key principle**: When generating CLAUDE.md files for other projects, always follow **progressive disclosure** - keep them concise (under 200 lines), include only universally-applicable instructions, and reference external docs for details.

## Tech Stack

- **Templates**: Markdown-based templates with `{{PLACEHOLDER}}` syntax
- **Subagents**: `.claude/agents/*.md` with YAML frontmatter
- **Commands**: `.claude/commands/*.md` slash command definitions
- **Skills**: `skills/*/SKILL.md` agent skill definitions
- **Documentation**: Best practices and guides in `docs/`

## Project Structure

```
project-scaffolder/
├── CLAUDE.md                    # This file
├── .claude/
│   ├── commands/               # Slash commands for scaffolding
│   │   ├── scaffold.md         # Interactive setup wizard
│   │   ├── scaffold-react.md   # Quick React setup
│   │   ├── scaffold-python.md  # Quick Python setup
│   │   ├── generate-claude-md.md   # Generate from existing project
│   │   ├── create-subagent.md  # Create new subagent
│   │   └── create-skill.md     # Create new skill
│   └── agents/
│       └── project-analyzer.md # Analyzes projects (uses Haiku)
├── templates/                   # Templates for generated files
│   ├── claude-md/              # CLAUDE.md templates by stack
│   │   ├── react-typescript.md
│   │   ├── python-api.md
│   │   ├── fullstack.md
│   │   └── minimal.md
│   ├── commands/               # Slash command templates
│   │   ├── review.md
│   │   ├── test-and-commit.md
│   │   └── fix-issue.md
│   ├── agents/                 # Subagent templates
│   │   ├── code-reviewer.md
│   │   ├── debugger.md
│   │   └── researcher.md
│   └── skills/
│       └── SKILL.template.md
├── skills/
│   └── project-setup/          # Skill for setting up projects
│       └── SKILL.md
└── docs/                        # Best practices documentation
    ├── best-practices.md       # CLAUDE.md writing guide
    ├── agent-patterns.md       # Agent workflow patterns
    ├── skill-guide.md          # How to write skills
    └── subagent-guide.md       # How to create subagents
```

## Available Commands

### Scaffolding Commands
- `/project:scaffold` - Interactive project setup wizard
- `/project:scaffold-react` - Quick React/TypeScript project setup
- `/project:scaffold-python` - Quick Python project setup
- `/project:generate-claude-md` - Generate CLAUDE.md from existing project

### Creation Commands
- `/project:create-subagent` - Create a specialized subagent definition
- `/project:create-skill` - Create a new agent skill

### Built-in Commands
- `/agents` - Manage and create subagents interactively

## Development Workflow

### Working on Templates

When editing or adding templates:

1. **Understand the target use case** - Read docs/best-practices.md for CLAUDE.md guidelines
2. **Use placeholder syntax** - `{{VARIABLE_NAME}}` for values to be filled
3. **Keep templates concise** - CLAUDE.md templates should guide toward <200 lines
4. **Include verification steps** - Every template should list commands to verify work
5. **Test on real projects** - Apply template to actual project to validate

### Adding New Templates

To add a template for a new stack:

```bash
# 1. Create template file
touch templates/claude-md/your-stack.md

# 2. Follow existing template structure:
#    - Project description
#    - Tech stack
#    - Commands (with placeholders)
#    - Verification steps
#    - File boundaries

# 3. Add corresponding slash command (optional)
touch .claude/commands/scaffold-your-stack.md
```

### Testing Slash Commands

1. Modify command in `.claude/commands/`
2. Type `/project:<command-name>` to test
3. Verify it expands correctly and provides clear instructions

### Creating Subagents

Follow the pattern in `.claude/agents/project-analyzer.md`:

```yaml
---
name: agent-name
description: When to use this agent (be specific about "use proactively" if desired)
tools: Read, Grep, Glob  # Optional - inherits all if omitted
model: haiku             # Optional - sonnet/opus/haiku/inherit
---

[Detailed system prompt with specific instructions]
```

## Verification

Before committing changes:

1. **Template syntax** - Verify all `{{PLACEHOLDERS}}` are clear and descriptive
2. **Markdown formatting** - Ensure valid markdown (no broken syntax)
3. **Reference validity** - Check that referenced files/paths exist
4. **Best practices adherence** - Templates should follow docs/best-practices.md

```bash
# Check for placeholder consistency
grep -r "{{" templates/

# Validate markdown files
find . -name "*.md" -type f | head -10
```

## File Boundaries

- **Safe to edit**:
  - `templates/**/*` - All template files
  - `.claude/commands/*.md` - Slash command definitions
  - `.claude/agents/*.md` - Subagent definitions
  - `docs/*.md` - Documentation
  - `skills/*/SKILL.md` - Skill definitions

- **Careful editing**:
  - `CLAUDE.md` - Follow best practices (docs/best-practices.md)

- **Never touch**:
  - `.git/` - Git internals

## Key Principles for Generated CLAUDE.md Files

When using this scaffolder to generate CLAUDE.md files for other projects:

### 1. Less Is More
- Target <200 lines
- Include only universally-applicable instructions
- Move specific workflows to slash commands

### 2. WHAT/WHY/HOW Framework
- **WHAT**: Tech stack, structure, key files
- **WHY**: Purpose, architectural decisions, conventions
- **HOW**: Commands to run, verification steps, boundaries

### 3. Never Send an LLM to Do a Linter's Job
- Reference linter configs, don't duplicate rules
- Include commands to run linters, not style guidelines

### 4. Make It Verifiable
- List specific commands Claude can run
- Include test/lint/typecheck commands
- Provide clear success criteria

## Reference Documentation

For detailed guidance on working with Claude Code:

- **CLAUDE.md Best Practices**: docs/best-practices.md
- **Agent Patterns**: docs/agent-patterns.md
- **Skill Guide**: docs/skill-guide.md
- **Subagent Guide**: docs/subagent-guide.md

For latest official best practices, consult:
- https://www.anthropic.com/engineering/claude-code-best-practices
- https://code.claude.com/docs/en/sub-agents

## Common Tasks

### Generate CLAUDE.md for Existing Project
```bash
/project:generate-claude-md /path/to/project
```

### Create New Project from Template
```bash
/project:scaffold
# Then follow interactive prompts
```

### Add Custom Subagent
```bash
/project:create-subagent
# Or manually create in .claude/agents/
```

### Test Template Changes
1. Edit template in `templates/`
2. Use `/project:generate-claude-md` on test project
3. Verify output in test project's CLAUDE.md

## Extended Thinking

For complex scaffolding decisions, use thinking triggers:
- `"think"` - Basic template selection
- `"think hard"` - Custom template generation
- `"think harder"` - Complex multi-stack projects

Example: *"Think hard about the best CLAUDE.md structure for a monorepo with React frontend and Python backend"*

---

**Note**: This CLAUDE.md is for working ON the scaffolder itself. The templates in `templates/claude-md/` are examples of CLAUDE.md files for OTHER projects.
