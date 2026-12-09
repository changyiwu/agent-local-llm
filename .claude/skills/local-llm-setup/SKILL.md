---
name: local-llm-setup
description: 在一台電腦上從零把 Ollama 裝好並接進 OpenCode（一台機器做一次），支援 Windows 與 Apple Silicon macOS。當使用者說「設定本地模型」「裝 Ollama」「新電腦要裝本地模型」「在 OpenCode 用本機模型」「接本機大模型」「Ollama 設定」「設定 Gemma」「本地模型上下文太小」「檢查本地模型設定」「Ollama 升級後檢查一下」時，請一定要使用此技能。會依顯示卡 VRAM（Mac 則依統一記憶體）自動選一顆實測過的 Gemma 當主力模型、設定 Ollama 全域上下文長度、揪出桌面 app 覆蓋設定的問題，並寫進 opencode.json。只想加入、試跑、量速度或刪除某一顆模型（例如試跑千問）時，改用 local-llm-model。
---

# local-llm-setup — 本機模型接進 OpenCode（新電腦設定）（Claude Code 入口）

本技能的正本在專案的 `.agents/skills/local-llm-setup/`（Codex、OpenCode、Antigravity 直接讀那裡；Claude Code 只讀 `.claude/skills/`，所以這裡只放入口，不放副本）。

**立刻讀 repo 根目錄的 `.agents/skills/local-llm-setup/SKILL.md` 並照它做**；正本說的「本技能資料夾」指 `.agents/skills/local-llm-setup/`（不是本檔位置），共用函式庫在 `.agents/lib/LocalLlm.ps1`。沒讀完正本前不要動工。

要改技能就改正本；本檔只在 `name`／`description` 變動時同步更新這兩欄。
