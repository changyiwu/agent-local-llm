# agent-local-llm

> 跨 Agent 的專案藍圖（AGENTS.md 開放標準），每個 session 都會讀。Claude Code 由 `CLAUDE.md` 的 `@AGENTS.md` 載入本檔。

## 專案簡介

讓 OpenCode 透過 Ollama 呼叫本機大模型。產出是兩個專案級技能（正本在 `.agents/skills/`）與一個共用的 PowerShell 7 函式庫 `.agents/lib/LocalLlm.ps1`：

- `local-llm-setup`：一台電腦做一次。偵測顯示卡、選模型、裝 Ollama、設全域上下文、寫 `opencode.json`、送訊息驗證、比對 server log；`-Check` 檢查現況。
- `local-llm-model`：一直重複做。`-Add` 加入任何模型並用 Modelfile 給專屬上下文、`-Bench` 量速度與 CPU/GPU 分配、`-Remove` 刪乾淨、`-List`。

用法、選型表與實測數字在 `README.md`。

## 待辦

- [ ] 在實體 Mac 上驗證 macOS 路徑（目前只有邏輯與 plist 格式的測試）：LaunchAgent 與 Ollama 的啟動順序、等效 VRAM 比例、macOS 桌面 app 會不會用 GUI 設定覆蓋上下文、MLX 後端與 GGUF 的差距
- [ ] 24GB 以上的卡全 GPU 跑 `gemma4:31b-it-qat` 與 `31b-it-q8_0`（`26b-a4b-it-qat` 已在 32GB VRAM 上測過，31B 只在 16GB 卡上用 CPU offload 測過）
- [ ] 用同一個沙盒比較 `gemma4:12b` 與 `qwen3.8:27b` 的 agent 表現，一併驗「搜尋名稱時不分大小寫」這條規則有沒有用
- [ ] `LocalLlm.ps1` 的 Windows on ARM 理由文字仍寫「走不走 CUDA 尚未實機驗證」，實機已確認會用 GPU；統一記憶體那條分支（`nvidia-smi` 回 `[N/A]`）仍只有假資料的測試

## 動手前先讀

以下規則不在本檔、不會自動載入。做到哪一塊，就先整份讀完那一份再動手；符合好幾列就每一份都讀。

| 要做的事 | 先讀 |
|---|---|
| 改任何 `.ps1`（函式庫或兩個技能的腳本） | `docs/rules/腳本.md`，加上 `docs/rules/測試.md` |
| 改 `tests/`、跑測試 | `docs/rules/測試.md` |
| 量速度或顯存、跑 `opencode run`、比較模型、升級 Ollama 之後 | `docs/rules/實機量測.md` |

## 專案專屬規則

**結構**

- 技能依任務頻率拆（一次性的設定／重複的模型管理），不依模型家族拆。
- 共用函式庫是 dot-source 的 `.ps1`，不要改成 `.psm1`：模組讀不到呼叫端的 `$Yes`、`$SkipInstall`。它只定義常數與函式、不執行流程；放在 `.agents/lib/`，不放進任一技能資料夾。
- 兩個技能只放專案層級，不裝全域、不跑 `skill-sync`（它們依賴 `.agents/lib/`，單獨複製出去跑不起來）。`.claude/skills/` 的入口只有 `name`／`description`，正本的這兩欄有變就兩邊一起改。
- 自動選型（`$GpuProfiles`、`$CpuProfiles`、Mac 的換算）只收本專案實測過的模型。其他家族與 MLX tag 不進選型表，用 `local-llm-model -Add` 手動加入。
- 選型表的 `MinVram` 用 15／23／31／46，不用標稱整數（16GB 的卡實際回報約 15.9 GB）。`SizeGB` 是磁碟下載大小，不可拿來推算顯存佔用。8GB 那階一定用 `-it-qat` 版本。

**腳本**

- 衍生模型命名固定 `<tag>-ctx<k>`。`-Remove` 找衍生模型的正則必須綁「`-ctx` 加數字」，刪 `gemma4:12b` 不可連 `gemma4:12b-it-qat` 一起刪。
- 寫 `opencode.json` 只改 `provider.ollama` 那一支，寫入前備份，不覆寫整份。`contextLength` 不是合法欄位，遇到就移除。

**實機量測與代跑**

- Agent 代跑會詢問的腳本時，先向使用者列出會被自動同意的步驟（下載、建衍生模型、寫 `opencode.json`、卸載其他模型），確認後才加 `-Yes`。`-Check`、`-List` 不會詢問。

## 工作約定

- 同步：GitHub `changyiwu/agent-local-llm`（公開）；舊網址 `agent-gemma` 由 GitHub 自動轉址；Obsidian 筆記 `agent-local-llm/專案工作流程.md`。
- 開工先讀 `handoff.md`，收工整份重寫。它不進 git，只放下一個 session 要用的事。
- 本檔只放長期有效的規則。歷史、決策理由、踩坑經過寫 Obsidian 筆記，或看 `git log`。
- 回應與文件用繁體中文。產出放 `output/`，不進 git。
