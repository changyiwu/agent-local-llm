# agent-local-llm

> 跨 Agent 的專案藍圖（AGENTS.md 開放標準），每個 session 都會讀。Claude Code 由 `CLAUDE.md` 的 `@AGENTS.md` 載入本檔。

## 專案簡介

讓 OpenCode 透過 Ollama 呼叫本機大模型。產出是兩個專案級技能（正本在 `.agents/skills/`）與一個共用的 PowerShell 7 函式庫 `.agents/lib/LocalLlm.ps1`：

- `local-llm-setup`：一台電腦做一次。偵測顯示卡、選模型、裝 Ollama、設全域上下文、寫 `opencode.json`、送訊息驗證、比對 server log；`-Check` 檢查現況。
- `local-llm-model`：一直重複做。`-Add` 加入任何模型並用 Modelfile 給專屬上下文、`-Bench` 量速度與 CPU/GPU 分配、`-Remove` 刪乾淨、`-List`。

用法、選型表與實測數字在 `README.md`。

## 待辦

- [ ] 在實體 Mac 上驗證 macOS 路徑（目前只有邏輯與 plist 格式的測試）：LaunchAgent 與 Ollama 的啟動順序、等效 VRAM 比例、macOS 桌面 app 會不會用 GUI 設定覆蓋上下文、MLX 後端與 GGUF 的差距
- [ ] 24GB 以上的卡全 GPU 跑選型表上面幾階（目前只在 16GB 卡上用 CPU offload 測過 MoE 與 31B）
- [ ] 用同一個沙盒比較 `gemma4:12b` 與 `qwen3.8:27b` 的 agent 表現，一併驗「搜尋名稱時不分大小寫」這條規則有沒有用
- [ ] `LocalLlm.ps1` 的 Windows on ARM 理由文字仍寫「走不走 CUDA 尚未實機驗證」，實機已確認會用 GPU；統一記憶體那條分支（`nvidia-smi` 回 `[N/A]`）仍只有假資料的測試

## 專案專屬規則

**結構**

- 技能依任務頻率拆（一次性的設定／重複的模型管理），不依模型家族拆。
- 共用函式庫是 dot-source 的 `.ps1`，不要改成 `.psm1`：模組讀不到呼叫端的 `$Yes`、`$SkipInstall`。它只定義常數與函式、不執行流程；放在 `.agents/lib/`，不放進任一技能資料夾。
- 兩個技能只放專案層級，不裝全域、不跑 `skill-sync`（它們依賴 `.agents/lib/`，單獨複製出去跑不起來）。`.claude/skills/` 的入口只有 `name`／`description`，正本的這兩欄有變就兩邊一起改。
- 自動選型（`$GpuProfiles`、`$CpuProfiles`、Mac 的換算）只收本專案實測過的模型。其他家族與 MLX tag 不進選型表，用 `local-llm-model -Add` 手動加入。
- 選型表的 `MinVram` 用 15／23／31／46，不用標稱整數（16GB 的卡實際回報約 15.9 GB）。`SizeGB` 是磁碟下載大小，不可拿來推算顯存佔用。8GB 那階一定用 `-it-qat` 版本。

**腳本**

- `#requires -Version 7.0` 不可拿掉：`ConvertFrom-Json -AsHashtable` 與讀 `.jsonc` 註解都只有 pwsh 7 有。
- 腳本與測試都開 `Set-StrictMode -Version Latest`。讀 Ollama API 回應一律走 `Get-JsonProp`，不直接取屬性（各版本、各模型的欄位會缺）。
- 上下文要在兩處各設：Ollama 端（`OLLAMA_CONTEXT_LENGTH` 或 Modelfile）決定實際載入多少，`limit.context` 只告訴 OpenCode 上限。`num_ctx` 從 OpenAI 相容端點傳不進去，要逐一模型控制只能用 Modelfile 的 `PARAMETER num_ctx`。
- 判斷實際生效的全域上下文看 server log 的 `server config` 那行，不看環境變數：Ollama 桌面 app 會拿 GUI 設定覆蓋它。由新到舊找 `server*.log`，取檔內最後一次匹配；正則必須綁 `OLLAMA_CONTEXT_LENGTH:` 前綴（同一段 log 有 `default_num_ctx=4096` 這個誘餌）。`-Check` 與主流程收尾都要做這個比對。
- `limit.context` 大於實際上下文要報警（前文會被悄悄截掉），小於不用。
- OpenCode 的能力旗標依 `/api/show` 的 `capabilities` 設定，不寫死；讀不到時只開 `tool_call`。
- 衍生模型命名固定 `<tag>-ctx<k>`。`-Remove` 找衍生模型的正則必須綁「`-ctx` 加數字」，刪 `gemma4:12b` 不可連 `gemma4:12b-it-qat` 一起刪。
- 寫 `opencode.json` 只改 `provider.ollama` 那一支，寫入前備份，不覆寫整份。`contextLength` 不是合法欄位，遇到就移除。
- `opencode.json` 與 `opencode.jsonc` 並存時 OpenCode 兩份都讀：兩份都要盤點，另一份也定義 `provider.ollama` 時要警告。寫入目標：有給 `-ConfigPath` 就寫那份；沒給時只有 `.jsonc` 存在才寫 `.jsonc`，其餘寫 `.json`。寫回會清掉註解，所以建議使用者只留 `.json`。
- 讀 VRAM 不可用 `Win32_VideoController.AdapterRAM`（32-bit，超過 4GB 失真）：NVIDIA 走 `nvidia-smi`，其餘讀登錄檔的 `qwMemorySize`。`nvidia-smi` 可能回 `[N/A]`，用 `TryParse`。判斷 ARM 看 `OSArchitecture`，不看 pwsh 自己的架構。
- macOS 只支援 Apple Silicon，Intel Mac 在偵測階段直接 throw 並說明原因。環境變數要做兩層：`launchctl setenv` 加一個 `RunAtLoad` 的 LaunchAgent（前者活不過重開機），`-Check` 要檢查 plist。等效 VRAM 的比例（36GB 以下 70%、以上 80%）是估的。
- `-Bench` 的量法固定：原生 `/api/generate`、`think=false`（只對有 thinking 能力的模型帶）、`num_predict=300`、不帶 `num_ctx`、冷載入那次不列入。改了量法，新舊數字就不能比。
- 重啟 Ollama 或量顯存前，`ollama`、`ollama app`、`llama-server` 三個行程都要結束；漏掉 `llama-server` 顯存不會釋放。

**測試**

```powershell
pwsh -NoProfile -File ./tests/test-local-llm-setup.ps1
pwsh -NoProfile -File ./tests/test-local-llm-model.ps1
```

- 改到 `.agents/lib/LocalLlm.ps1` 兩支都要跑。
- 隔離測試不連網、不安裝、不下載或刪除模型、不動使用者環境變數、不碰真正的 `opencode.json`。會打 Ollama 或 registry 的函式不放進來，只測它們背後的純函式。
- 函式庫直接 dot-source，主腳本用 AST 抽函式。選型表與顯卡篩選也從腳本抽，不在測試裡另抄一份。
- 兩個誘餌案例不可刪：log 裡的 `default_num_ctx=4096`、同前綴的 `gemma4:12b-it-qat`。
- StrictMode 下 `[xml]` 要從 `DocumentElement` 往下取（plist 帶 DOCTYPE）。macOS 的系統呼叫在 Windows 測不到，plist 的 XML 組裝要留在 `New-MacLaunchAgentXml` 這個獨立函式裡。

**實機量測與代跑**

- Agent 代跑會詢問的腳本時，先向使用者列出會被自動同意的步驟（下載、建衍生模型、寫 `opencode.json`、卸載其他模型），確認後才加 `-Yes`。`-Check`、`-List` 不會詢問。
- Ollama 升級後跑一次 `-Check`：升級可能把桌面 app 的 context length 打回出廠的 32768。
- 量顯存用 `nvidia-smi --query-gpu=memory.used` 取載入前後的差值，不看 `ollama ps` 的 SIZE（CONTEXT 欄可信）。筆電量速度要接電源。
- 測 `opencode run` 不可用 `timeout` 包，也不可放進巢狀 bash 腳本，兩種都會卡死在啟動階段。要限時就背景執行，事後 `Stop-Process`。
- `opencode run --format json` 重導到檔案時，跑完才一次寫入。有沒有在跑看 `ollama ps`，不看輸出檔大小。
- 判斷模型有沒有真的執行某個步驟，看 JSON 事件裡 `type=tool_use` 的工具序列與 `git diff`，不看模型的回覆文字（它會聲稱驗證過但沒執行）。
- 模型不照 `AGENTS.md` 做時，先確認規則有沒有載入：`opencode run --dir <專案> "不要使用任何工具，直接根據你的系統指示回答：AGENTS.md 規定了什麼？"`，工具呼叫數為 0 又答得出來就是有載入。
- 清理殘留行程用行程名篩選（`-Filter "Name='opencode.exe'"`），不要用會出現在清理指令自身的字串比對 `CommandLine`。小寫 `opencode.exe` 是 CLI，大寫 `OpenCode.exe` 是桌面 app。
- 用 `until ... sleep` 等背景工作時，殺掉工作也要連等待迴圈一起停。
- 做模型比較實驗時，沙盒的檔案內容與規則原文要一起記進 Obsidian 筆記，否則下次無法重現。現有的沙盒在筆記的踩坑筆記裡。

## 工作約定

- 同步：GitHub `changyiwu/agent-local-llm`（公開）；舊網址 `agent-gemma` 由 GitHub 自動轉址；Obsidian 筆記 `agent-local-llm/專案工作流程.md`。
- 開工先讀 `handoff.md`，收工整份重寫。它不進 git，只放下一個 session 要用的事。
- 本檔只放長期有效的規則。歷史、決策理由、踩坑經過寫 Obsidian 筆記，或看 `git log`。
- 回應與文件用繁體中文。產出放 `output/`，不進 git。
