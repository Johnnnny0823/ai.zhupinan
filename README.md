# 竹聘安 AI｜移工聘僱合規與安全輔助平台

**協助雇主將移工許可函與通報文件轉為有法源與雙重驗算期限的待辦清單，並為市府承辦人提供角色隔離的處分書草稿檢核工作區。**｜115 年新竹政策黑客松決賽入圍作品

> **定位與限制**：本系統為使用合成資料的競賽決賽示範系統。示範結果僅供理解流程，實際案件之法定期限與行政處分仍須由當事人或主管機關確認。LINE 排程與查詢目前以模擬串接測試，政府系統正式介接仍待驗證。

---

## 專案概述（Project Overview）

聘僱移工的家庭與產業雇主常因不熟悉《就業服務法》及相關子法規定，在收到聘僱許可函或入國通知後，漏報健檢、通報或展延期限而面臨罰鍰。**竹聘安 AI** 提供兩條獨立的工作流：一方面協助雇主經由「本機 OCR 遮蔽 → 公文欄位擷取 → 人工確認 → 規則引擎雙重驗算」建立有法源依據的待辦與 LINE 提醒；另一方面為市府承辦人提供獨立的「七項處分書草稿檢核」工作區。

**設計原則**：

- **確定性期限計算**：期限推算完全由規則引擎與辦公日曆負責，並以 NumPy 獨立驗算，不交由生成模型推算日期。
- **人機協作核對（Human-in-the-loop）**：所有擷取日期均須經雇主逐欄核對後才寫入待辦；資料不足時明確顯示「需人工確認」。
- **角色與案件嚴格隔離**：承辦人僅能檢視處分書草稿與法規問答，無法開啟任何雇主案件、文件與證明。
- **隱私最小化**：上傳原件不持久化，文字於本機 PII 遮蔽後才送入模型。

---

## 研究背景與開發目的（Motivation & Purpose）

移工聘僱合規流程橫跨勞動部、衛福部與地方政府多項法規，且公文格式繁多、期限計算常涉及「工作日」與「國定假日」換算。過去雇主多半仰賴紙本記事或仲介口頭提醒，一旦錯失期限即可能違法受罰；而承辦人在審核處分書草稿時，也需耗時逐項比對法條要件是否齊備。

本專案的目的不僅在於簡化合規管理，更在於將**資安與個資防護（PII 遮蔽、案件隔離、Prompt Injection 防護、SQL 執行期限制）**內建於政務／法規 AI 系統設計中。

---

## 主要功能（Key Features）

| 功能 | 說明 | 狀態 |
|---|---|---|
| 雇主公文擷取與核對 | 支援文字 PDF 與雜湊掃描圖（本機 PaddleOCR），擷取日期與原文片段供逐欄確認 | Implemented |
| 雙重驗算期限規則引擎 | 依確認基準日、適用法條與 2026/2027 辦公日曆計算期限，NumPy 獨立驗算 | Implemented |
| 法規問答（RAG） | 結合 Qdrant + BGE 中文向量、BM25 與白話詞彙對照，由伺服器回填官方原文 | Implemented |
| 承辦人處分書草稿檢核 | 獨立登入進行七項處分要件檢核，列出缺漏與補查方向 | Implemented |
| LINE 期限提醒（選用） | 一次性配對碼綁定帳號，於期限前 30 / 14 / 7 / 3 / 0 天推播或查詢待辦 | Implemented (模擬串接) |
| 每月法規同步檢查 | GitHub Actions 檢查六部官方法規修訂與索引完整性（469 條） | Implemented |

---

## 沒有竹聘安 vs 有竹聘安（Before vs After）

| 面向 | 沒有竹聘安（傳統人工合規流程） | 有竹聘安（本系統設計） |
|---|---|---|
| **公文解讀與待辦建立** | 雇主自行閱讀冗長公文並人工推算通報與健檢截止日，容易漏算 | 擷取欄位與原文片段，經雇主核對後自動建立附法源與官方入口之待辦 |
| **期限計算可靠度** | 人工對照日曆易算錯工作日，或直接依賴 LLM 產生錯誤日期 | 確定性規則引擎搭配辦公日曆與 NumPy 獨立驗算，資料不足顯示「需人工確認」 |
| **承辦人草稿審查** | 人工逐條翻閱六部法規核對處分書要件是否缺漏 | 七項檢核自動化對照來源片段與法條要件（離線基準 29/30 缺漏偵測） |
| **個資與公文隱私** | 直接把完整姓名／身分證／許可函貼給雲端聊天機器人 | 原件不持久化，僅雜湊比對之掃描圖執行本機 PaddleOCR，經 PII 遮蔽後送模型 |
| **權限與存取隔離** | 共用帳號或缺乏案件歸屬檢查，可能導致跨案件資料誤讀 | 一次性登入碼、嚴格案件歸屬驗證、承辦端完全隔離雇主案件 |

---

## 系統畫面（Screenshots）

> 以下為本機合成資料展示畫面。

| 雇主核對公文擷取欄位 | 確認後建立有法源的待辦 |
|---|---|
| ![雇主確認公文擷取欄位](docs/screenshots/baseline-2026-11-16/2-ai-extracted-confirm-1280.jpg) | ![確認後產生待辦](docs/screenshots/s02-2026-11-17/3-checked-then-5-tasks-1280.jpg) |
| **承辦人處分書草稿檢核** | |
| ![承辦人處分書草稿檢核](docs/screenshots/baseline-2026-11-16/4-officer-penalty-check-1280.jpg) | |

---

## 系統架構與流程設計（Architecture & Workflows）

### 系統角色隔離與合規架構

![竹聘安 AI 角色隔離與合規輔助架構](docs/diagrams/system-architecture.svg)

### 公文遮蔽、期限雙重驗算與待辦建立流程

![竹聘安公文遮蔽、期限雙重驗算與待辦建立流程](docs/diagrams/core-workflow.svg)

---

## 資安與隱私防護設計（Security & Privacy Controls）

| 防護層面 | 實作機制與邊界 | 對應模組／檔案 |
|---|---|---|
| **一次性登入與雙重限流** | 示範登入碼使用後即失效；依帳號與 ASGI 連線來源限制錯誤嘗試，本機啟動器停用代理標頭防偽造 IP | [`demo/server/auth.py`](demo/server/auth.py) |
| **角色與案件隔離** | 雇主僅能存取自身案件與待辦；承辦端隔離於獨立草稿檢核；寫入 API 檢查 `Origin` 並停用案件快取 | [`demo/server/domain.py`](demo/server/domain.py)、[`demo/server/app.py`](demo/server/app.py) |
| **SQL 注入與執行期權限限制** | SQLite 業務查詢全採參數綁定，並於執行期連線限制操作權限（拒絕變更結構、附加 DB 與載入擴充） | [`demo/server/db.py`](demo/server/db.py) |
| **Prompt Injection 防護** | 模型指令與公文／檢索資料分區傳入，限制 CLI 工具；法規問答只採模型選出的有效條號，由伺服器回填官方原文 | [`demo/server/prompts.py`](demo/server/prompts.py) |
| **上傳最小化與 PII 遮蔽** | 原件不落盤持久化；僅雜湊比對通過之掃描圖執行本機 PaddleOCR；純文字遮蔽通過 266 筆測試（0 洩漏、0 誤遮） | [`demo/server/storage.py`](demo/server/storage.py)、[`validation/scripts/privacy.py`](validation/scripts/privacy.py) |
| **LINE Webhook 隔離** | 一次性配對碼綁定雇主帳號，Webhook 驗證簽章，查詢與推播嚴格限定該雇主待辦 | [`demo/server/notifications.py`](demo/server/notifications.py) |

---

## 驗證與快速開始（Verification & Quick Start）

- **173 項本機測試**（2026-11-23）：涵蓋案件隔離、登入限流、文件核對與規則回歸，全部通過。
- **離線基準重播**：假日期限 33/33、保留問答 10/10、處分書缺漏偵測 29/30。
- **純文字隱私測試**：266 筆合成測項，0 筆洩漏、0 筆關鍵資訊誤遮。

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r demo/requirements.lock.txt
Copy-Item demo/.env.example demo/.env
.venv\Scripts\python -m demo.run seed
.venv\Scripts\python -m demo.run serve
```

執行回歸測試：

```powershell
.venv\Scripts\python -m pytest demo/tests -q
.venv\Scripts\python -m demo.verify_baseline
```
