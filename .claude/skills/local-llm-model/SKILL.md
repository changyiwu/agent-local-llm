---
name: local-llm-model
description: 在已經設定好 Ollama 的電腦上加入、試跑、量速度、移除單一模型，並同步 OpenCode 設定。當使用者說「試跑 XX 模型」「裝千問」「裝 Qwen」「加一顆模型到 OpenCode」「這顆模型跑得動嗎」「量一下速度」「模型掉到 CPU 了」「刪掉這個模型」「清掉用不到的模型」「列出本機模型」「本機有哪些模型」時，請一定要使用此技能。支援 Ollama registry 上任何模型（Qwen、Gemma、Llama…），下載前會先估權重塞不塞得進顯存，可用 Modelfile 給單一模型專屬上下文而不動全域設定。這台還沒裝過 Ollama 時先用 local-llm-setup。
---

# local-llm-model — 加入、試跑、移除單一模型（Claude Code 入口）

本技能的正本在專案的 `.agents/skills/local-llm-model/`（Codex、OpenCode、Antigravity 直接讀那裡；Claude Code 只讀 `.claude/skills/`，所以這裡只放入口，不放副本）。

**立刻讀 repo 根目錄的 `.agents/skills/local-llm-model/SKILL.md` 並照它做**；正本說的「本技能資料夾」指 `.agents/skills/local-llm-model/`（不是本檔位置），共用函式庫在 `.agents/lib/LocalLlm.ps1`。沒讀完正本前不要動工。

要改技能就改正本；本檔只在 `name`／`description` 變動時同步更新這兩欄。
