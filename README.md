# dev-toolkit

Development pipeline plugin for Claude Code. 10 specialized agents + 5 orchestration skills.

## Install

```bash
# 1. Add marketplace
/plugin marketplace add ITu-Dev/claude-dev-toolkit-plugin

# 2. Install plugin
/plugin install dev-toolkit@dev-toolkit
```

Or test locally:
```bash
claude --plugin-dir ./dev-toolkit
```

## Skills

| Skill | Command | Use case |
|-------|---------|----------|
| Quick Fix | `/dev-toolkit:quick-fix` | Single-file bugs, obvious fixes |
| Dev Cycle | `/dev-toolkit:dev-cycle` | New features, complex bugs |
| Design Debate | `/dev-toolkit:design-debate` | Architecture decisions |
| Refactor Cycle | `/dev-toolkit:refactor-cycle` | Tech debt, code restructuring |
| UI Craft | `/dev-toolkit:ui-craft` | New screens, UI components |

### Examples

```
/dev-toolkit:quick-fix test UserAuth fails with "token expired"
/dev-toolkit:dev-cycle add form validation to SettingsPage
/dev-toolkit:design-debate CSS variables vs Tailwind config for theming
/dev-toolkit:refactor-cycle simplify src/theme/ — too much duplication
/dev-toolkit:ui-craft notification settings page with toggle switches
```

## Agents

| Agent | Model | Role |
|-------|-------|------|
| analyzer | opus | Bug diagnosis, root cause analysis |
| architect | sonnet | Architecture validation |
| architect-proposer | opus | Solution design |
| architect-challenger | opus | Design critique |
| developer | sonnet | Code implementation |
| reviewer | sonnet | Code review |
| tester | sonnet | Test writing & execution |
| ui-designer | opus | UI/UX design specs |
| ui-crafter | sonnet | UI component implementation |
| ui-critic | sonnet | Visual quality review |

**opus** — deep reasoning (analysis, design, debate).
**sonnet** — fast execution (code, tests, checklists).

## How to choose

```
Single-file bug?        → /dev-toolkit:quick-fix
New feature?            → /dev-toolkit:dev-cycle
Architecture decision?  → /dev-toolkit:design-debate
Tech debt?              → /dev-toolkit:refactor-cycle
New UI screen?          → /dev-toolkit:ui-craft
```

## Auto-install for your team

Add to your project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "dev-toolkit": {
      "source": {
        "source": "github",
        "repo": "ITu-Dev/claude-dev-toolkit-plugin"
      }
    }
  },
  "enabledPlugins": {
    "dev-toolkit@dev-toolkit": true
  }
}
```

Team members will be prompted to install when they trust the project folder.

## License

MIT
