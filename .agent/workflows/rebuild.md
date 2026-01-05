---
description: rebuild project
---

check if python .venv created or not, if not exist, invoke workflow: /setup
invoke workflow: /dosign
check if current implementation match the ai_design_prompt.md
after implemented and pass the sanity test, evaluate current project and have a PROJECT_OVERVIEW.md in ${workspaceFolder}/ folder.