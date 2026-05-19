# Changelog

## 19/05/2026 @ 21:20:00 IST

### Changed
- **Unified Global 100 Skills Pruning**: Unified both custom and pre-installed skills to exactly 100 skills overall in the IDE. Pruned the local workspace `skills` folder to 82 custom skills, updated `custom-skills/plugin.json`, and deleted 18 pre-installed/third-party skills that were determined to be least useful (particularly niche bioinformatics databases under the `science` plugin).

## 19/05/2026 @ 21:13:00 IST

### Removed
- **Further pruned skills catalog**: Deleted 51 intermediate skill directories to reduce total active skills down to exactly 100 (99 top-ranked skills + [antigravity-skill-orchestrator](file:///Users/zach/Desktop/skills/antigravity-skill-orchestrator)) to prevent skill overloading.

## 19/05/2026 @ 21:11:00 IST

### Added
- **Restored meta skill**: Restored [antigravity-skill-orchestrator](file:///Users/zach/Desktop/skills/antigravity-skill-orchestrator) as the primary meta orchestration skill for task evaluation and routing.

### Removed
- **Consolidated and pruned skills catalog**: Deleted 1,294 redundant, duplicate, and hyper-specific skill directories (such as hyper-specific Azure SDKs, Odoo modules, Apify scrapers, TDD/FP variants, and niche celebrity personas) to retain only 150 highly curated, broadly useful core skills in the workspace.
