---
Template: Synced note
Path: /Sources/obstagent/obsta/data/obsta-defaults.toml
---
## *~~Purpose~~*

*~~В `File content` хранится TOML-шаблон, который входит в wheel. При первой инициализации `obsta init` копирует его в `config.toml` рабочего каталога obsta (`~/.obsta` по умолчанию). Здесь правят общие значения для новых установок. Свой ник и пути к хранилищам пользователь задаёт в рабочем конфиге. [[Conventions/Конфигурирование obsta]]~~*

## *~~Actions~~*

- [ ] *~~Создать файл по `Path` из блока `File content`, если файл отсутствует. [[Conventions/Синхронизованные заметки]]~~*
- [ ] *~~Удалить файл по `Path`. [[Conventions/Синхронизованные заметки]]~~*

## *~~File content~~*

```toml
vaults = []
nickname = ""
subagent = "codex"

[theseus]
orchestrator = "gpt-6.2-sol/medium"
planner = "gpt-6.2-sol/high"
coder_light = "gpt-6-luna/medium"
coder = "gpt-6.2-sol/medium"
coder_heavy = "gpt-6.2-sol/high"
reviewer = "gpt-6.2-sol/high"
evaluator = "gpt-6.2-sol/medium"
```
