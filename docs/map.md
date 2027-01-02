# Skill Factory Structure

```
skill-factory/
├── CLAUDE.md                           # Agent instructions for this project
├── update-docs                         # Bash wrapper to update documentation
├── skills                              # Install script: symlink/copy skills into ~/.claude/skills or project
├── playground/                         # Throw-away exploratory code (gitignored)
├── scripts/                            # Automation scripts
│   ├── sources.txt                     # URLs to fetch docs from
│   ├── fetch_anthropic_skill_docs.py   # Fetch latest Anthropic docs
│   ├── fetch_skill_creator.py          # Fetch latest skill-creator from GitHub
│   ├── fetch_writing_for_agents.py   # Fetch Matt Pocock's writing-for-agents skill (MIT)
│   ├── next_iteration.py               # Mint fresh iteration-N dir in an eval workspace
│   ├── test_next_iteration.py          # Tests for next_iteration.py
│   ├── patch_eval_viewer.py            # Re-apply local viewer fix (inline text for extensionless outputs) after update-docs
│   ├── test_patch_eval_viewer.py       # Tests for patch_eval_viewer.py
│   └── export-refactoring-attempt      # Export a refactoring attempt for review
├── docs/                               # All knowledge about creating skills
│   ├── knowledge/
│   │   ├── anthropic-skill-docs/       # Official Anthropic skill documentation
│   │   │   ├── overview.md             # What skills are, why they exist, core concepts
│   │   │   ├── skills.md               # Implementation syntax, structure, usage patterns
│   │   │   ├── best-practices.md       # Proven patterns, common pitfalls, guidelines
│   │   │   ├── sub-agents.md           # Subagent configuration (context: fork)
│   │   │   └── hooks-guide.md          # Hooks and skill integration
│   │   ├── writing-for-agents/       # Matt Pocock's authoring theory (vendored, MIT — see ATTRIBUTION.md)
│   │   │   ├── SKILL.md                # Context pointers, information hierarchy, leading words, pruning
│   │   │   └── SKILL-MECHANICS.md      # Frontmatter, invocation choice, router skills
│   │   └── anthropic-skill-creator/     # Anthropic's skill-creator (eval infrastructure)
│   │       ├── SKILL.md                # Main skill-creator instructions
│   │       ├── agents/                 # Grader, comparator, analyzer agents
│   │       ├── scripts/                # Eval runner, benchmarks, description optimizer
│   │       ├── eval-viewer/            # HTML eval viewer and report generator
│   │       ├── references/             # JSON schemas for evals, grading, benchmarks
│   │       └── assets/                 # HTML templates for trigger eval review
│   ├── create_new_skill-process.md     # Instructions for creating skills
│   ├── create_evals-process.md        # Instructions for evaluating skills
│   ├── map.md                          # This file - repository structure
│   ├── upstream-skills.md              # Registry of skills imported from third-party repos
│   └── project.md                      # Project-specific information
└── output_skills/                      # Created skills organized by category
    ├── testing/                        # tdd, nullables, approval-tests, bdd-with-approvals, mutation-testing, test-desiderata
    ├── design/                         # align, c4-diagrams, hexagonal-architecture, event-modeling, collaborative-design, domain-modeling, grill-with-docs, modern-cli-design, prototype
    ├── learning/                       # socratic-learning
    ├── practices/                      # refactoring, refinement-loop, code-simplifier, complexity-review, do-task, hamburger-method, incident-response, small-safe-steps, story-splitting, thin-wrappers, thinkies, capturing-project-knowledge, demo-with-narration, growing-outside-in-systems, hotspots
    ├── strategy/                       # strategy-kernel, behavior-okrs, llm-council
    ├── productivity/                   # handoff, grilling, grill-me, wait-what
    ├── tools/                          # traductor-bilingue
    ├── ai/                             # ai-patterns, creating-process-files, ce-retro, extract-knowledge
    │   └── claude-code/                # creating-hooks, launching-agent-teams, refactoring-team, writing-statuslines
    └── developer-tools/                # writing-bash-scripts, using-uv, git-worktrees, dockerfile-review, herdr, playwright-cli, wizard
```

Eval workspaces are created as siblings to skill directories, named `{skill-name}-workspace/` (e.g., `c4-diagrams-workspace/`). They are gitignored and not tracked.

## Purpose

- **docs/**: All instructional material and fetched dependencies for creating and evaluating skills
- **output_skills/**: Completed skills, each in a category subfolder. Symlinked to `~/.claude/skills/` via the `./skills` script
- **CLAUDE.md**: Project instructions — overrides the Anthropic skill-creator plugin
