# Agent Skills for Building Energy Modeling & R Packages

A curated collection of [Agent Skills](https://agentskills.io) for building energy simulation and R packages maintained by [Hongyuan Jia](https://github.com/hongyuanjia).

Compatible with **Claude Code**, **Antigravity**, **Codex**, **Cursor**, and any agent supporting the open `SKILL.md` standard.

## Available Skills

| Skill | Target Package | Scope |
|---|---|---|
| [`eplusr`](skills/eplusr/SKILL.md) | [`eplusr`](https://github.com/hongyuanjia/eplusr) (`>= 0.18.0`) | IDF/IDD editing, EPW weather QA/QC, single/group/parametric EnergyPlus runs, DuckDB SQLite outputs, `Schedule:Compact`, 3D geometry/viewer, pure-R IDF version upgrades (`v7.2`–`v26.2`), and the experimental EnergyPlus library API (`eplus_api()`, `eplus_session()`, `eplus_plugin()`) |
| [`eplustar`](skills/eplustar/SKILL.md) | [`eplustar`](https://github.com/hongyuanjia/eplustar) | Targetopia `targets` factories (`tar_eplus_*`), zero-R6 `format = "file"` EnergyPlus pipelines, lightweight `nanoparquet` `data.table` storage (`tar_eplus_format_parquet()`), and reproducible Research Compendium scaffolding (`use_eplustar()`) |

## Installation

### Option 1: Skills CLI (recommended — works across Claude Code, Cursor, Codex, Antigravity, etc.)

```bash
npx skills add hongyuanjia/skills
```

To install a specific skill only:

```bash
npx skills add hongyuanjia/skills --skill eplusr
```

### Option 2: Claude Code Plugin Marketplace

Inside Claude Code:

```text
/plugin marketplace add hongyuanjia/skills
/plugin install eplusr@hongyuanjia-skills
```

### Option 3: Manual Clone & Symlink

```bash
git clone https://github.com/hongyuanjia/skills.git ~/hongyuanjia-skills

# Universal Agent Skills path (~/.agents/skills)
mkdir -p ~/.agents/skills
ln -s ~/hongyuanjia-skills/skills/eplusr ~/.agents/skills/eplusr

# Or Claude Code global skills path (~/.claude/skills)
mkdir -p ~/.claude/skills
ln -s ~/hongyuanjia-skills/skills/eplusr ~/.claude/skills/eplusr
```

## Repository Structure

Each skill lives under `skills/<skill-name>/` and follows progressive disclosure:

```text
skills/
├── .claude-plugin/
│   └── marketplace.json      # Claude Code marketplace catalog
├── skills/
│   ├── eplusr/
│   │   ├── SKILL.md          # Core instructions & quick-reference dispatch
│   │   ├── references/       # Topic-specific manuals loaded on demand
│   │   └── evals/            # Prompt-based evaluation tasks
│   └── eplustar/
│       └── SKILL.md          # Core instructions, API signatures, recipes & gotchas
├── LICENSE
└── README.md
```

## License

MIT © [Hongyuan Jia](https://github.com/hongyuanjia)
