---
Template: Synced note
Path: /.gitignore
---
## Назначение
[[Синхронизованная заметка|Синхронизованная заметка]] для .gitignore в корне хранилища. 

Строки, начинающиеся с `# obsta-history:` показывают, какие файлы попадают в [[Ветка истории|ветку истории]] несмотря на нахождение в .gitignore.
## Действия
- [ ] Проверить, нет ли среди неотслеживаемых файлов новых служебных файлов, а если есть - предложить правила для .gitignore.
## File content
```gitignore
# Python
__pycache__/
*.py[cod]

# macOS
.DS_Store

# Obsidian workspace state
.obsidian/workspace.json
.obsidian/workspace-mobile.json

/.worktrees/

# Local editor, agent and user settings
/.codex/
/.obsidian/
/Configs/obsta.local.md
# obsta-history: /Configs/obsta.local.md

.obsta-experiments/
# obsta-history: .obsta-experiments/
```
