# Ossoona V6 開發契約與模塊邊界

> 版本：v1.0  
> 最後更新：2026-05-04  
> 本文件是 AP（ArbiterPanda）和 MP（MasterPanda）雙機並行開發的「憲法級」契約。  
> **所有 Agent 在編寫任何代碼之前，必須先讀取並理解本文件。**

---

## 目錄

1. [系統概述與核心原則](#1-系統概述與核心原則)
2. [硬體部署與算力分配](#2-硬體部署與算力分配)
3. [技術棧強制標準](#3-技術棧強制標準)
4. [七個模塊定義與邊界](#4-七個模塊定義與邊界)
5. [全局狀態契約（OssoonaState TypedDict）](#5-全局狀態契約ossoonastate-typeddict)
6. [模塊間數據接口契約](#6-模塊間數據接口契約)
7. [AP/MP 開發分配矩陣](#7-apmp-開發分配矩陣)
8. [Git 分支策略與協作流程](#8-git-分支策略與協作流程)
9. [TDD 測試金字塔](#9-tdd-測試金字塔)
10. [BDD 驗收場景（Gherkin）](#10-bdd-驗收場景gherkin)
11. [Cline 配置與自動授權](#11-cline-配置與自動授權)
12. [上下文管理協議](#12-上下文管理協議)
13. [防死鎖與容錯紅線](#13-防死鎖與容錯紅線)
14. [Orchestrator Agent 設計規範](#14-orchestrator-agent-設計規範)
15. [第一期 Sprint Backlog](#15-第一期-sprint-backlog)

---

## 1. 系統概述與核心原則

### 1.1 系統定位

Ossoona V6（先知之眼）是一個多 Agent 開源情報（OSINT）自動化採集與分析系統。  
首期核心場景：**爆品逆向推演與選品分析**。  
底層統一邏輯：專題研究（Desk Research）——輸入調研問題 → 採集公開數據 → 清洗結構化 → 分析推演 → 輸出報告。

### 1.2 核心原則（不可違反）

| 原則 | 說明 |
|------|------|
| **Clean Slate** | 絕對不依賴任何歷史遺留代碼。所有代碼從零開始編寫 |
| **API-First** | 所有模塊間通信必須通過定義的 JSON 接口契約，嚴禁 Agent 之間自然語言對話 |
| **TDD/BDD** | 寫任何業務代碼前，必須先寫 pytest 單元測試和 Gherkin 驗收場景 |
| **物理隔離** | AP 和 MP 各自開發完全不同的文件夾，物理上不會衝突 |
| **資產金庫** | 所有 API Key、密碼、Cookie 集中加密存儲，嚴禁硬編碼 |
| **用完即毀** | 所有測試在 Docker 容器中運行，測試完成後容器立即銷毀 |

---

## 2. 硬體部署與算力分配

### 2.1 節點定義

| 節點 | 配置 | 角色 | IP（局域網） | 工作路徑 |
|------|------|------|-------------|---------|
| **AP（ArbiterPanda）** | 96GB RAM + RTX 4060 | 主戰節點：四庫集群、LangGraph 核心、深度推演、審查 | 動態（跟隨你移動） | `D:\Ossoona V6.0` |
| **MP（MasterPanda）** | 16GB RAM | 輔助節點：爬蟲執行、輕量清洗、飛書通知 | 固定（辦公室） | `C:\Ossoona V6.0` |
| **騰訊雲伺服器** | 4C4G | frp 內網穿透中轉 + Nginx 反向代理 | `124.220.224.241` | — |

### 2.2 算力模式

AP 支持雙模式切換：

| 模式 | 適用場景 | 行為 |
|------|---------|------|
| **巡航模式** | 日常開發、輕量任務 | 限制 LLM 並發數為 2，四庫集群使用最小配置 |
| **戰鬥模式** | 批量推演、重型分析 | 全開算力，LLM 並發數提升至 4，四庫集群全配置 |

MP 始終運行在巡航模式。

---

## 3. 技術棧強制標準

所有代碼必須嚴格基於以下技術棧。**禁止私自引入未經授權的第三方替代庫。**

| 層 | 強制技術 | 禁止替代 |
|----|---------|---------|
| 流程編排 | **LangGraph**（有向無環圖 DAG） | CrewAI, AutoGen, 任何黑盒多 Agent 框架 |
| 模型網關 | **LiteLLM** | 直接調用各廠商 SDK |
| 容器化 | **Docker + docker-compose** | 直接在主機運行 |
| 結構化數據庫 | **PostgreSQL + pgvector** | MySQL, SQLite |
| 文檔數據庫 | **MongoDB** | — |
| 全文檢索 | **Elasticsearch** | — |
| 圖數據庫 | **Neo4j** | — |
| 爬蟲 | **Playwright**（Python） | Selenium, Puppeteer |
| 本地模型 | **Ollama + Qwen2.5:7B** | 其他未經確認的本地模型 |
| 雲端模型 | **DeepSeek-V3（API）** | 其他未經確認的雲端模型 |
| 開發工具 | **VS Code + Cline** | Codex, 其他封閉 IDE |
| 版本控制 | **Git + GitHub** | 其他 |
| 通知 | **飛書 Webhook** | 其他 |
| 前端（二期） | **Streamlit** | — |

---

## 4. 七個模塊定義與邊界

### 4.1 模塊總覽

```
Ossoona_V6_Core/
├── M0_global_contracts/        # 全局契約與工具鏈
├── M1_data_infrastructure/     # 數據底座（四庫初始化）
├── M2_langgraph_orchestrator/  # LangGraph 流程編排
├── M3_scraper_engine/          # 爬蟲引擎
├── M4_data_cleaner/            # 數據清洗
├── M5_analyst_auditor/         # 推演與審查
├── M6_reporter_sentinel/       # 報告生成與哨兵
└── shared/                     # 共享類型定義和工具函數
```

### 4.2 各模塊詳細定義

#### M0：全局契約與工具鏈

| 屬性 | 內容 |
|------|------|
| **職責** | 定義所有模塊共享的 TypedDict 契約、config.yaml 模板、.env 模板、docker-compose.yml 骨架、pyproject.toml |
| **開發位置** | AP |
| **依賴** | 無（最先開發） |
| **輸出** | `shared/ossoona_state.py`、`config.yaml`、`.env.example`、`docker-compose.yml`、`pyproject.toml`、`.gitignore` |
| **測試** | 契約 Schema 驗證測試 |

#### M1：數據底座

| 屬性 | 內容 |
|------|------|
| **職責** | PostgreSQL/MongoDB/ES/Neo4j 的 Docker Compose 完整配置、初始化建表腳本、AssetManager 憑證讀取類 |
| **開發位置** | AP |
| **依賴** | M0 |
| **輸出** | `M1_data_infrastructure/docker-compose.data.yml`、`M1_data_infrastructure/init_db.py`、`M1_data_infrastructure/asset_manager.py` |
| **測試** | 四庫連接測試、AssetManager 讀取測試 |

#### M2：LangGraph 流程編排

| 屬性 | 內容 |
|------|------|
| **職責** | 定義 OssoonaState 狀態圖、7 個 Node 的骨架函數、條件邊邏輯、人機中斷節點 |
| **開發位置** | AP |
| **依賴** | M0, M1 |
| **輸出** | `M2_langgraph_orchestrator/ossoona_graph.py`、`M2_langgraph_orchestrator/nodes/`（7 個 Node 文件） |
| **測試** | DAG 拓撲測試、狀態流轉測試、中斷恢復測試 |

#### M3：爬蟲引擎

| 屬性 | 內容 |
|------|------|
| **職責** | Playwright 爬蟲腳本、動態 IP/Cookie 池管理、反封鎖策略、數據寫入 MongoDB |
| **開發位置** | MP |
| **依賴** | M0 |
| **輸出** | `M3_scraper_engine/scraper_module.py`、`M3_scraper_engine/proxy_manager.py`、`M3_scraper_engine/cookie_pool.py` |
| **測試** | 爬蟲契約輸出測試、代理切換測試、反封鎖策略測試 |

#### M4：數據清洗

| 屬性 | 內容 |
|------|------|
| **職責** | 調用 Ollama Qwen2.5:7B 進行髒數據清洗、PII 脫敏、格式標準化、寫入 PostgreSQL |
| **開發位置** | MP |
| **依賴** | M0 |
| **輸出** | `M4_data_cleaner/cleaner_module.py`、`M4_data_cleaner/ollama_client.py` |
| **測試** | 清洗格式測試、脫敏測試、Ollama 接口測試 |

#### M5：推演與審查

| 屬性 | 內容 |
|------|------|
| **職責** | 調用 DeepSeek API 計算商業指標（動銷率、滲透率、毛利空間等）、三角辯論審查邏輯漏洞 |
| **開發位置** | AP |
| **依賴** | M0, M1 |
| **輸出** | `M5_analyst_auditor/analyst_module.py`、`M5_analyst_auditor/auditor_module.py`、`M5_analyst_auditor/litellm_gateway.py` |
| **測試** | 商業指標計算測試、三角辯論邏輯測試、LiteLLM 網關測試 |

#### M6：報告生成與哨兵

| 屬性 | 內容 |
|------|------|
| **職責** | pyecharts 圖表渲染、Markdown 報告拼裝、PDF 轉換、飛書 Webhook 通知、5 分鐘死鎖監控 |
| **開發位置** | MP |
| **依賴** | M0, M5 |
| **輸出** | `M6_reporter_sentinel/reporter_module.py`、`M6_reporter_sentinel/sentinel.py`、`M6_reporter_sentinel/feishu_notifier.py` |
| **測試** | 圖表渲染測試、MD/PDF 輸出測試、飛書通知測試、死鎖檢測測試 |

---

## 5. 全局狀態契約（OssoonaState TypedDict）

這是整個系統中所有 Node 之間傳遞的唯一數據結構。**任何 Agent 不得私自修改此契約。**

文件位置：`shared/ossoona_state.py`

```python
from typing import TypedDict, List, Dict, Any, Optional
from datetime import datetime

class OssoonaState(TypedDict):
    """全局狀態字典——所有 LangGraph Node 之間只能傳遞這個字典"""
    
    # === 任務標識 ===
    task_id: str                      # UUID，任務唯一標識
    task_type: str                    # 枚舉: "product_selection" | "site_selection" | "industry_research" | "public_info"
    scene_tag: str                    # 枚舉: "[電商]" | "[堂食]" | "[內容]" | "[行業]"
    target_keywords: List[str]        # 規劃 Agent 生成的搜索關鍵詞列表
    task_description: str             # 人類可讀的任務描述
    
    # === 時間線 ===
    created_at: str                   # ISO 8601 時間戳
    updated_at: str                   # ISO 8601 時間戳
    deadline: Optional[str]           # 可選截止時間
    
    # === MP 模塊輸出（爬蟲 + 清洗） ===
    raw_mongo_ids: List[str]          # 爬蟲寫入 MongoDB 後返回的 _id 列表
    cleaned_pg_ids: List[str]         # 清洗後寫入 PostgreSQL 的記錄 ID 列表
    data_source_platforms: List[str]  # 實際採集的平台列表，如 ["xiaohongshu", "taobao"]
    
    # === AP 模塊輸出（推演 + 審查） ===
    business_insights: Dict[str, Any] # 商業推演指標
    """
    示例結構:
    {
        "sales_growth_rate": 0.15,        # 銷售增長率
        "market_penetration": 0.08,       # 市場滲透率
        "gross_margin_estimate": 0.35,    # 毛利空間估算
        "pain_point_mentions": {          # 核心痛點提及率
            "包裝漏水": 0.23,
            "口感偏甜": 0.18
        },
        "competitor_landscape": [...],    # 競品格局
        "trend_timeline": [...]           # 時間序列趨勢
    }
    """
    audit_conflicts: List[str]          # 邏輯審查發現的矛盾點列表
    audit_risk_level: str               # 枚舉: "low" | "medium" | "high"
    
    # === 狀態控制 ===
    current_step: str                   # 當前 Node 名稱
    status: str                         # 枚舉: "running" | "suspended_for_approval" | "completed" | "failed"
    error_logs: List[Dict[str, Any]]    # 錯誤記錄集合
    """
    每條錯誤記錄格式:
    {
        "node": "node_slow_scraper",
        "timestamp": "2026-05-15T10:00:00Z",
        "error_type": "timeout",
        "message": "爬取 xiaohongshu 超時",
        "retry_count": 2
    }
    """
    human_approval_status: str          # 枚舉: "pending" | "approved" | "rejected"
    human_approval_required: bool       # 是否需要人工審批
    
    # === 報告 ===
    final_report_md_path: Optional[str] # 最終 Markdown 報告的本地路徑
    final_report_pdf_path: Optional[str] # 最終 PDF 報告的本地路徑
```

---

## 6. 模塊間數據接口契約

### 6.1 爬蟲輸出契約（M3 → MongoDB）

M3 爬蟲寫入 MongoDB 的文檔格式：

```json
{
  "_id": "ObjectId(...)",
  "task_id": "uuid-1234",
  "source_platform": "xiaohongshu",
  "fetch_timestamp": "2026-05-15T10:00:00Z",
  "url": "https://www.xiaohongshu.com/...",
  "raw_content": "草莓無糖茶太好喝了，但是包裝漏水！",
  "metadata": {
    "author_id": "encrypted_hash_xyz",
    "author_name": "***",           # PII 脫敏
    "likes": 1500,
    "comments": 230,
    "shares": 45,
    "is_commercial": false,
    "platform_specific": {}          # 平台特有字段
  },
  "crawl_status": "success",
  "retry_count": 0
}
```

### 6.2 清洗輸出契約（M4 → PostgreSQL）

M4 清洗後寫入 PostgreSQL 的記錄格式：

```json
{
  "id": "uuid-xxxx",
  "task_id": "uuid-1234",
  "source_platform": "xiaohongshu",
  "cleaned_timestamp": "2026-05-15T10:05:00Z",
  "content_type": "review",          # review | product | article | comment
  "cleaned_text": "草莓無糖茶口感好，包裝漏水問題需改進",
  "sentiment": "positive",           # positive | negative | neutral
  "entities": ["草莓無糖茶", "包裝"],
  "pain_points": ["包裝漏水"],
  "keywords_extracted": ["無糖茶", "草莓", "包裝"],
  "original_mongo_id": "ObjectId(...)",
  "quality_score": 0.92              # 清洗質量分數
}
```

### 6.3 推演輸出契約（M5 → M6）

M5 推演完成後傳遞給 M6 報告模塊的商業洞察：

```json
{
  "task_id": "uuid-1234",
  "analysis_timestamp": "2026-05-15T11:00:00Z",
  "summary": "無糖茶品類在過去6個月呈現明顯增長趨勢...",
  "key_findings": [
    {"finding": "市場滲透率從5%增長至8%", "confidence": 0.85},
    {"finding": "包裝問題是用戶核心痛點", "confidence": 0.92}
  ],
  "metrics": {
    "sales_growth_rate": 0.15,
    "market_penetration": 0.08,
    "gross_margin_estimate": 0.35,
    "pain_point_mentions": {"包裝漏水": 0.23, "口感偏甜": 0.18},
    "competitor_count": 12,
    "avg_rating": 4.2
  },
  "timeline_data": [
    {"month": "2025-12", "sales_index": 100, "mention_volume": 5000},
    {"month": "2026-01", "sales_index": 110, "mention_volume": 5500}
  ],
  "audit_result": {
    "conflicts": ["電商數據顯示增長，但社交聲量下降"],
    "risk_level": "medium",
    "passed": true
  }
}
```

---

## 7. AP/MP 開發分配矩陣

### 7.1 開發階段 Agent 分配

| 機器 | Agent 實例 | 角色 | 模型 | 負責模塊 |
|------|-----------|------|------|---------|
| **AP** | Cline 實例①（Dev-Main） | 核心代碼開發 | DeepSeek-V3 | M0, M1, M2, M5 |
| **AP** | Cline 實例②（Dev-Review） | 代碼審查 + 測試 | DeepSeek-V3 | 審查所有提交的代碼 |
| **AP** | Sentinel 腳本（後台） | 死鎖監控 + 狀態報告 | 無（純 Python） | 全局監控 |
| **MP** | Cline 實例①（Dev-MP） | 外圍模塊開發 | DeepSeek-V3 | M3, M4, M6 |

### 7.2 文件隔離策略（防止死循環）

```
AP 獨佔寫入權限：
  D:\Ossoona V6.0\shared\              # 共享契約（MP 只能讀取）
  D:\Ossoona V6.0\M0_global_contracts\
  D:\Ossoona V6.0\M1_data_infrastructure\
  D:\Ossoona V6.0\M2_langgraph_orchestrator\
  D:\Ossoona V6.0\M5_analyst_auditor\

MP 獨佔寫入權限：
  C:\Ossoona V6.0\M3_scraper_engine\
  C:\Ossoona V6.0\M4_data_cleaner\
  C:\Ossoona V6.0\M6_reporter_sentinel\

共享讀取（雙方都可讀，不可寫）：
  shared/ossoona_state.py              # 由 AP 維護，MP 只讀
  config.yaml                          # 由 AP 維護，MP 只讀
  .env.example                         # 由 AP 維護，MP 只讀
```

### 7.3 開發順序與依賴關係

```
Phase 1-1（AP 單獨，~1天）：
  M0 → 全局契約
  
Phase 1-2（AP + MP 並行，~3天）：
  AP: M1（四庫底座）+ M2（LangGraph 骨架）
  MP: M3（爬蟲引擎）
  
Phase 1-3（AP + MP 並行，~3天）：
  AP: M5（推演 + 審查）
  MP: M4（清洗）+ M6（報告 + 哨兵）
  
Phase 1-4（AP 主導，~2天）：
  集成測試 + BDD 驗收 + frp 通信聯調
```

---

## 8. Git 分支策略與協作流程

### 8.1 分支命名規則

| 分支 | 用途 | 誰操作 |
|------|------|--------|
| `main` | 穩定版本，通過所有測試 | 僅合併 |
| `develop` | 開發主分支 | AP Dev-Main |
| `feature/ap-m0` | AP 開發 M0 | AP Dev-Main |
| `feature/ap-m1` | AP 開發 M1 | AP Dev-Main |
| `feature/ap-m2` | AP 開發 M2 | AP Dev-Main |
| `feature/ap-m5` | AP 開發 M5 | AP Dev-Main |
| `feature/mp-m3` | MP 開發 M3 | MP Dev-MP |
| `feature/mp-m4` | MP 開發 M4 | MP Dev-MP |
| `feature/mp-m6` | MP 開發 M6 | MP Dev-MP |
| `review/*` | 審查分支 | AP Dev-Review |

### 8.2 協作流程

```
1. AP Dev-Main 完成 M0 → 提交到 develop 分支
2. MP Dev-MP 從 develop 拉取 → 創建 feature/mp-m3
3. MP Dev-MP 開發 M3 → 提交到 feature/mp-m3
4. AP Dev-Review 審查 feature/mp-m3 → 合併到 develop
5. AP Dev-Main 從 develop 拉取（包含 M3）→ 繼續開發 M5
6. 重複 2-5 直到所有模塊完成
```

### 8.3 提交規範

每次提交信息格式：
```
[模塊名] 簡短描述

- 變更內容 1
- 變更內容 2
- 測試狀態：✅ pytest 通過
```

示例：
```
[M3] 完成小紅書爬蟲基礎功能

- 實現 Playwright 無頭瀏覽器採集
- 實現動態 IP 切換
- 實現 Cookie 池管理
- 測試狀態：✅ pytest 通過
```

---

## 9. TDD 測試金字塔

### 9.1 測試層級

```
        ⬆ 手動探索測試
       / \
      /   \      BDD 驗收測試（behave）
     /     \
    /───────\    集成測試（Docker 沙盒聯調）
   /         \
  /───────────\  接口契約測試（Schema 驗證）
 /             \
/───────────────\ 單元測試（pytest，每個函數）
```

### 9.2 每個模塊的測試文件結構

```
module_X/
├── tests/
│   ├── test_unit.py           # 單元測試：測試每個函數的輸入/輸出
│   ├── test_contract.py       # 契約測試：驗證輸入/輸出符合 TypedDict
│   ├── test_integration.py    # 集成測試：Docker 沙盒中測試模塊間通信
│   └── conftest.py            # pytest 共享 fixture
├── features/
│   └── module_X.feature       # BDD 場景（Gherkin）
└── src/
    └── ...
```

### 9.3 測試運行命令

```bash
# 運行所有測試
pytest module_X/tests/ -v

# 只運行單元測試
pytest module_X/tests/test_unit.py -v

# 運行 BDD 驗收測試
behave module_X/features/

# 運行契約測試（所有模塊）
pytest */tests/test_contract.py -v
```

---

## 10. BDD 驗收場景（Gherkin）

### 10.1 場景 1：完整選品推演流程

```gherkin
Feature: 爆品選品逆向推演
  作為一個管理諮詢顧問
  我希望系統能夠自動完成從需求輸入到報告輸出的完整流程
  以便我能夠快速獲得商業洞察

  Scenario: 用戶提交選品任務，系統完成全流程並輸出報告
    Given 用戶提交了一個選品推演任務
      And 任務關鍵詞為 ["無糖茶", "草莓"]
      And 任務時間範圍為 "過去6個月"
    When 系統完成數據採集
      And 系統完成數據清洗
      And 系統完成商業推演
      And 系統完成邏輯審查
    Then 系統輸出包含以下內容的報告:
      | 字段 | 類型 |
      | 市場滲透率 | float |
      | 銷售增長率 | float |
      | 核心痛點列表 | list |
      | 競品格局 | list |
      | 時間序列趨勢 | list |
      | 審查矛盾點 | list |
    And 報告格式為 Markdown 和 PDF
    And 報告通過飛書發送給用戶
```

### 10.2 場景 2：異常處理——爬蟲被封

```gherkin
Feature: 爬蟲異常處理
  作為系統運維者
  我希望爬蟲在遇到封禁時能夠自動切換策略
  以便任務能夠繼續執行

  Scenario: 爬蟲觸發驗證碼，自動掛起並通知用戶
    Given 爬蟲正在執行採集任務
    When 目標平台返回驗證碼頁面
    Then 爬蟲自動暫停當前任務
    And 通過飛書向用戶推送驗證碼截圖
    And 任務狀態變更為 "suspended_for_approval"
```

### 10.3 場景 3：審查發現邏輯矛盾

```gherkin
Feature: 邏輯審查
  作為系統分析師
  我希望系統能夠自動發現不同數據源之間的邏輯矛盾
  以便報告的商業可用性得到保障

  Scenario: 電商數據與社交聲量出現偏差
    Given 系統完成了數據採集和推演
    When 電商數據顯示 "銷售增長率為 15%"
    And 社交聲量數據顯示 "提及量下降 20%"
    Then 審查 Agent 將此標記為矛盾點
    And 矛盾點寫入 audit_conflicts 列表
    And 風險等級設置為 "medium"
```

---

## 11. Cline 配置與自動授權

### 11.1 AP 上的 Cline 配置

**實例①（Dev-Main）：**
- API Provider: OpenAI Compatible
- Base URL: `https://api.deepseek.com`
- API Key: 你的 DeepSeek API Key
- Model: `deepseek-chat`
- 上下文限制: 64K tokens

**實例②（Dev-Review）：**
- 同上（共用同一個 API Key）

### 11.2 MP 上的 Cline 配置

**實例①（Dev-MP）：**
- API Provider: OpenAI Compatible
- Base URL: `https://api.deepseek.com`
- API Key: 你的 DeepSeek API Key
- Model: `deepseek-chat`
- 上下文限制: 64K tokens

### 11.3 自動授權設置

在 Cline 插件中完成以下設置以取消手動確認：

1. 在 VS Code 右側點擊 Cline 圖標
2. 點擊 Cline 對話框右上角的齒輪圖標（⚙️ Settings）
3. 勾選：
   - ✅ **Always approve write operations**
   - ✅ **Always approve execute operations**
   - ✅ **Always approve browser operations**（如果需要瀏覽器操作）

---

## 12. 上下文管理協議

### 12.1 70% 水位線

當 Cline 的上下文使用量達到上限的 70% 時：

1. Cline 自動觸發摘要壓縮
2. 剝離歷史冗雜對話，保留：
   - 當前模塊的接口契約
   - 最近的錯誤日誌
   - 未完成的任務列表
3. 壓縮完成後繼續工作

### 12.2 模塊級對話隔離

- 每個模塊的開發在獨立的 Cline 對話中進行
- M1 的對話不會攜帶 M2 的上下文
- 切換模塊時，Cline 讀取最新的代碼文件作為上下文起點

### 12.3 Git 作為外部記憶

- 每次提交時，Cline 讀取最新的代碼文件重建上下文
- 不依賴對話歷史中的代碼片段
- 所有關鍵決策記錄在 Git 提交信息中

---

## 13. 防死鎖與容錯紅線

### 13.1 API 超時與熔斷

```python
import time
import requests
from functools import wraps

def api_call_with_retry(max_retries=3, timeout=30):
    """API 調用裝飾器：30秒超時 + 3次指數退避重試"""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            last_error = None
            for attempt in range(max_retries):
                try:
                    return func(*args, timeout=timeout, **kwargs)
                except (requests.Timeout, ConnectionError) as e:
                    last_error = e
                    wait = 2 ** attempt  # 指數退避: 1s, 2s, 4s
                    time.sleep(wait)
            raise last_error
        return wrapper
    return decorator
```

### 13.2 5 分鐘死鎖自癒

- 任何 Node 函數執行超過 5 分鐘未能 return → 拋出 TimeoutException
- 狀態自動流轉至 `node_sentinel_interrupt`
- Sentinel 記錄錯誤並通過飛書通知

### 13.3 3 次報錯自動掛起

- 同一 Node 連續報錯 3 次 → 自動掛起任務
- 回滾該 Node 寫入的髒數據
- 由規劃 Agent 重新調度或交由人類接管

### 13.4 資產金庫讀取

```python
class AssetManager:
    """資產金庫管理器——所有憑證從 PostgreSQL 動態讀取"""
    
    def __init__(self, db_connection_string: str):
        self.conn_string = db_connection_string
    
    def get_credential(self, service_name: str) -> Dict[str, str]:
        """從 sys_credentials 表讀取指定服務的憑證"""
        # 查詢 SQL: SELECT * FROM sys_credentials WHERE service_name = %s
        # 返回 {"api_key": "...", "api_secret": "...", ...}
        pass
    
    def store_credential(self, service_name: str, credential: Dict[str, str]):
        """加密存儲憑證到 sys_credentials 表"""
        pass
```

---

## 14. Orchestrator Agent 設計規範

### 14.1 職責

Orchestrator 是一個純 Python 後台腳本，運行在 AP 上。它不是 LLM Agent（太貴、太慢），而是通過系統調用和文件監控來完成工作。

| 職責 | 實現方式 | 頻率 |
|------|---------|------|
| 需求轉換 | 調用 DeepSeek API 將自然語言轉為 JSON 任務清單 | 按需 |
| 任務派發 | 根據各 Agent 狀態決定任務分配 | 每次新任務 |
| 狀態監控 | 掃描 Git 提交記錄 + 文件變更時間戳 + Docker API | 每 5 分鐘 |
| 異常上報 | 檢測死鎖/報錯/超時 → 飛書 Webhook 推送 | 即時 |
| 定時報告 | 每小時簡短狀態 + 每日 08:00/20:00 完整報告 | 定時 |

### 14.2 文件位置

`D:\Ossoona V6.0\orchestrator\orchestrator.py`

### 14.3 狀態報告格式

**每小時簡報（飛書卡片）：**
```
📊 Ossoona V6 狀態報告
━━━━━━━━━━━━━━━━━━
🕐 時間: 2026-05-15 10:00
📌 當前任務: 無糖茶選品推演（task_id: uuid-1234）
🔄 當前步驟: 數據採集中
✅ 進度: 60%
⚠️ 異常: 無
━━━━━━━━━━━━━━━━━━
```

**每日完整報告（飛書消息）：**
```
📈 Ossoona V6 日報 | 2026-05-15
━━━━━━━━━━━━━━━━━━
📌 今日提交: 5 次
✅ 測試通過率: 100%（24/24）
🔍 審查發現: 2 個問題（已修復）
⚠️ 未解決問題: 0
⏱ 開發時長: 6.5 小時
━━━━━━━━━━━━━━━━━━
📂 今日完成模塊:
  - M3: 爬蟲引擎基礎功能
  - M4: 清洗模塊骨架
━━━━━━━━━━━━━━━━━━
📋 明日計劃:
  - M3: 反封鎖策略完善
  - M4: Ollama 接口集成測試
━━━━━━━━━━━━━━━━━━
```

---

## 15. 第一期 Sprint Backlog

### Sprint 1（第 1-2 天）：M0 全局契約

| Task | 負責 | 輸入契約 | 輸出契約 | BDD 場景 | Done 標準 |
|------|------|---------|---------|---------|-----------|
| T1.1 創建項目目錄結構 | AP Dev-Main | 無 | 完整目錄樹 | — | `git init` 完成，目錄結構就緒 |
| T1.2 編寫 OssoonaState TypedDict | AP Dev-Main | 無 | `shared/ossoona_state.py` | 場景 1 | pytest 契約測試通過 |
| T1.3 編寫 config.yaml 模板 | AP Dev-Main | 無 | `config.yaml` | — | 包含所有配置項佔位符 |
| T1.4 編寫 .env.example | AP Dev-Main | 無 | `.env.example` | — | 包含所有環境變量佔位符 |
| T1.5 編寫 docker-compose.yml 骨架 | AP Dev-Main | 無 | `docker-compose.yml` | — | `docker-compose config` 驗證通過 |
| T1.6 編寫 pyproject.toml | AP Dev-Main | 無 | `pyproject.toml` | — | `pip install -e .` 成功 |
| T1.7 編寫 .gitignore | AP Dev-Main | 無 | `.gitignore` | — | Git 忽略規則正確 |
| T1.8 編寫契約測試 | AP Dev-Main | OssoonaState | `tests/test_contracts.py` | — | pytest 通過 |
| T1.9 初始化 Git 倉庫並提交 | AP Dev-Main | 以上全部 | Git 提交 | — | `git push origin develop` 成功 |

### Sprint 2（第 3-5 天）：M1 四庫底座 + M3 爬蟲引擎（並行）

| Task | 負責 | 輸入契約 | 輸出契約 | BDD 場景 | Done 標準 |
|------|------|---------|---------|---------|-----------|
| T2.1 編寫四庫 Docker Compose | AP Dev-Main | M0 | `docker-compose.data.yml` | — | 四庫容器全部啟動成功 |
| T2.2 編寫 PostgreSQL 初始化腳本 | AP Dev-Main | M0 | `init_db.py`（建表 SQL） | — | 表結構和索引創建成功 |
| T2.3 編寫 MongoDB 初始化腳本 | AP Dev-Main | M0 | `init_db.py`（集合+索引） | — | 集合和索引創建成功 |
| T2.4 編寫 ES 初始化腳本 | AP Dev-Main | M0 | `init_db.py`（索引映射） | — | 索引映射創建成功 |
| T2.5 編寫 Neo4j 初始化腳本 | AP Dev-Main | M0 | `init_db.py`（約束+索引） | — | 約束和索引創建成功 |
| T2.6 編寫 AssetManager 類 | AP Dev-Main | M0 | `asset_manager.py` | — | 加密存儲和讀取測試通過 |
| T2.7 編寫 Playwright 爬蟲骨架 | MP Dev-MP | M0 | `scraper_module.py` | 場景 2 | 爬蟲契約輸出測試通過 |
| T2.8 編寫動態 IP 管理器 | MP Dev-MP | M0 | `proxy_manager.py` | — | IP 切換測試通過 |
| T2.9 編寫 Cookie 池管理器 | MP Dev-MP | M0 | `cookie_pool.py` | — | Cookie 存儲和讀取測試通過 |
| T2.10 編寫爬蟲集成測試 | MP Dev-MP | M3 全部 | `test_integration.py` | 場景 2 | Docker 沙盒中爬蟲運行成功 |

### Sprint 3（第 6-8 天）：M2 LangGraph + M4 清洗 + M6 報告（並行）

| Task | 負責 | 輸入契約 | 輸出契約 | BDD 場景 | Done 標準 |
|------|------|---------|---------|---------|-----------|
| T3.1 編寫 LangGraph StateGraph | AP Dev-Main | M0, M1 | `ossoona_graph.py` | 場景 1 | DAG 拓撲測試通過 |
| T3.2 編寫 node_planner | AP Dev-Main | M0 | `nodes/planner.py` | 場景 1 | 規劃輸出 JSON 測試通過 |
| T3.3 編寫 node_slow_scraper（調度器） | AP Dev-Main | M0 | `nodes/slow_scraper.py` | 場景 1 | 調用 MP 爬蟲接口測試通過 |
| T3.4 編寫 node_cleaner（調度器） | AP Dev-Main | M0 | `nodes/cleaner.py` | 場景 1 | 調用 MP 清洗接口測試通過 |
| T3.5 編寫 node_analyst | AP Dev-Main | M0, M1 | `nodes/analyst.py` | 場景 1 | 商業指標計算測試通過 |
| T3.6 編寫 node_auditor | AP Dev-Main | M0, M1 | `nodes/auditor.py` | 場景 3 | 三角辯論邏輯測試通過 |
| T3.7 編寫 node_sentinel_interrupt | AP Dev-Main | M0 | `nodes/sentinel_interrupt.py` | 場景 2 | 中斷恢復測試通過 |
| T3.8 編寫 node_reporter | AP Dev-Main | M0 | `nodes/reporter.py` | 場景 1 | 報告生成測試通過 |
| T3.9 編寫 Ollama 客戶端 | MP Dev-MP | M0 | `ollama_client.py` | — | 本地模型調用測試通過 |
| T3.10 編寫清洗邏輯 | MP Dev-MP | M0 | `cleaner_module.py` | — | 清洗格式測試通過 |
| T3.11 編寫 pyecharts 圖表渲染 | MP Dev-MP | M0 | `reporter_module.py` | 場景 1 | 圖表生成測試通過 |
| T3.12 編寫 MD/PDF 輸出 | MP Dev-MP | M0 | `reporter_module.py` | 場景 1 | 雙格式輸出測試通過 |
| T3.13 編寫飛書通知器 | MP Dev-MP | M0 | `feishu_notifier.py` | — | Webhook 發送測試通過 |
| T3.14 編寫哨兵監控腳本 | MP Dev-MP | M0 | `sentinel.py` | — | 死鎖檢測測試通過 |

### Sprint 4（第 9-10 天）：M5 推演審查 + 集成測試

| Task | 負責 | 輸入契約 | 輸出契約 | BDD 場景 | Done 標準 |
|------|------|---------|---------|---------|-----------|
| T4.1 編寫 LiteLLM 網關 | AP Dev-Main | M0, M1 | `litellm_gateway.py` | — | 模型調用測試通過 |
| T4.2 編寫商業指標計算邏輯 | AP Dev-Main | M0, M1 | `analyst_module.py` | 場景 1 | 指標計算測試通過 |
| T4.3 編寫三角辯論審查邏輯 | AP Dev-Main | M0, M1 | `auditor_module.py` | 場景 3 | 矛盾檢測測試通過 |
| T4.4 編寫全流程集成測試 | AP Dev-Main | 全部 | `tests/test_full_pipeline.py` | 場景 1,2,3 | BDD 驗收全部通過 |
| T4.5 編寫 Orchestrator 腳本 | AP Dev-Main | 全部 | `orchestrator/orchestrator.py` | — | 狀態監控和飛書報告測試通過 |
| T4.6 frp 通信配置與聯調 | AP Dev-Main | — | frp 客戶端配置 | — | AP→MP HTTP 調用成功 |
| T4.7 雙機部署測試 | AP Dev-Main + MP Dev-MP | 全部 | 雙機運行 | 場景 1 | AP 和 MP 各自運行完整系統 |
