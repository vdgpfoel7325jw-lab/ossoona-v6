# Ossoona V6 第一期 Sprint 執行計畫

> 版本：v1.0  
> 最後更新：2026-05-04  
> 本文件定義第一期 10 天開發的 4 個 Sprint 執行計畫。  
> 每個 Sprint 包含：目標、任務清單、驗收標準、風險點。

---

## 目錄

1. [Sprint 0：環境初始化（第 0 天）](#sprint-0環境初始化第-0-天)
2. [Sprint 1：M0 全局契約 + M1 四庫底座（第 1-3 天）](#sprint-1m0-全局契約--m1-四庫底座第-1-3-天)
3. [Sprint 2：M2 LangGraph 流程編排（第 4-6 天）](#sprint-2m2-langgraph-流程編排第-4-6-天)
4. [Sprint 3：M5 推演與審查 + 集成測試（第 7-10 天）](#sprint-3m5-推演與審查--集成測試第-7-10-天)
5. [風險登記冊](#5-風險登記冊)
6. [每日站會模板](#6-每日站會模板)

---

## Sprint 0：環境初始化（第 0 天）

### 目標

在 AP 上完成開發環境搭建，確保所有工具鏈可用。

### 任務清單

| # | 任務 | 負責人 | 預計耗時 | 依賴 |
|---|------|--------|---------|------|
| 0.1 | 確認 Python 3.11.9 已安裝 | Cline | 5 分鐘 | 無 |
| 0.2 | 創建虛擬環境並安裝依賴 | Cline | 15 分鐘 | 0.1 |
| 0.3 | 安裝 Playwright 瀏覽器 | Cline | 10 分鐘 | 0.2 |
| 0.4 | 確認 Docker 運行正常 | Cline | 5 分鐘 | 無 |
| 0.5 | 確認 Ollama + Qwen2.5:7B 運行正常 | Cline | 5 分鐘 | 無 |
| 0.6 | 確認 Git 連接 GitHub 正常 | Cline | 5 分鐘 | 無 |
| 0.7 | 創建項目目錄結構 | Cline | 5 分鐘 | 無 |
| 0.8 | 編寫 `.env` 文件（從 `.env.example` 複製） | 廠長 | 5 分鐘 | 無 |

### 驗收標準

- [ ] `python --version` 輸出 `3.11.9`
- [ ] `pip list` 顯示所有依賴已安裝
- [ ] `playwright install chromium` 成功
- [ ] `docker ps` 顯示 Docker 運行中
- [ ] `ollama list` 顯示 `qwen2.5:7b`
- [ ] `git push` 成功
- [ ] 目錄結構完整

### 風險點

| 風險 | 概率 | 影響 | 應對 |
|------|------|------|------|
| Python 版本不匹配 | 低 | 高 | 使用 pyenv 或 conda 管理版本 |
| Docker 未啟動 | 中 | 高 | 以管理員身份啟動 Docker Desktop |
| Ollama 模型未下載 | 中 | 中 | 運行 `ollama pull qwen2.5:7b` |

---

## Sprint 1：M0 全局契約 + M1 四庫底座（第 1-3 天）

### 目標

建立所有模塊共享的基礎設施，啟動四庫集群。

### 任務清單

| # | 任務 | 文件位置 | 預計耗時 | 依賴 |
|---|------|---------|---------|------|
| 1.1 | 編寫 `shared/ossoona_state.py` | `shared/ossoona_state.py` | 30 分鐘 | Sprint 0 |
| 1.2 | 編寫 `config.yaml` | `config.yaml` | 15 分鐘 | Sprint 0 |
| 1.3 | 編寫 `docker-compose.yml`（四庫） | `docker-compose.yml` | 30 分鐘 | Sprint 0 |
| 1.4 | 啟動四庫集群 | 終端 | 10 分鐘 | 1.3 |
| 1.5 | 編寫 `M1_data_infrastructure/init_db.py` | `M1_data_infrastructure/init_db.py` | 45 分鐘 | 1.4 |
| 1.6 | 執行數據庫初始化 | 終端 | 10 分鐘 | 1.5 |
| 1.7 | 編寫 `M1_data_infrastructure/asset_manager.py` | `M1_data_infrastructure/asset_manager.py` | 30 分鐘 | 1.6 |
| 1.8 | 編寫 `tests/test_contracts.py` | `tests/test_contracts.py` | 20 分鐘 | 1.1 |
| 1.9 | 運行契約測試 | 終端 | 5 分鐘 | 1.8 |
| 1.10 | 編寫 `tests/test_db_init.py` | `tests/test_db_init.py` | 30 分鐘 | 1.6 |

### 驗收標準

- [ ] `docker-compose up -d` 成功啟動 4 個容器
- [ ] `pytest tests/test_contracts.py -v` 全部通過
- [ ] `pytest tests/test_db_init.py -v` 全部通過
- [ ] PostgreSQL 中可查詢到所有表
- [ ] MongoDB 連接正常
- [ ] Elasticsearch 連接正常
- [ ] Neo4j 連接正常
- [ ] AssetManager 可成功存儲和讀取憑證

### 風險點

| 風險 | 概率 | 影響 | 應對 |
|------|------|------|------|
| PostgreSQL 端口衝突 | 低 | 高 | 檢查 5432 端口是否被佔用 |
| Elasticsearch 啟動失敗 | 中 | 中 | 檢查 `vm.max_map_count` 系統參數 |
| Neo4j 內存不足 | 低 | 中 | 降低 `NEO4J_dbms_memory_heap_max__size` |

---

## Sprint 2：M2 LangGraph 流程編排（第 4-6 天）

### 目標

構建完整的 LangGraph 有向無環圖，實現 7 個 Node 的串聯。

### 任務清單

| # | 任務 | 文件位置 | 預計耗時 | 依賴 |
|---|------|---------|---------|------|
| 2.1 | 編寫 `node_planner.py` | `M2_langgraph_orchestrator/nodes/planner.py` | 45 分鐘 | Sprint 1 |
| 2.2 | 編寫 `node_slow_scraper.py` | `M2_langgraph_orchestrator/nodes/slow_scraper.py` | 45 分鐘 | Sprint 1 |
| 2.3 | 編寫 `node_cleaner.py` | `M2_langgraph_orchestrator/nodes/cleaner.py` | 45 分鐘 | Sprint 1 |
| 2.4 | 編寫 `node_analyst.py` | `M2_langgraph_orchestrator/nodes/analyst.py` | 60 分鐘 | Sprint 1 |
| 2.5 | 編寫 `node_auditor.py` | `M2_langgraph_orchestrator/nodes/auditor.py` | 60 分鐘 | Sprint 1 |
| 2.6 | 編寫 `node_sentinel_interrupt.py` | `M2_langgraph_orchestrator/nodes/sentinel_interrupt.py` | 30 分鐘 | Sprint 1 |
| 2.7 | 編寫 `node_reporter.py` | `M2_langgraph_orchestrator/nodes/reporter.py` | 45 分鐘 | Sprint 1 |
| 2.8 | 編寫 `ossoona_graph.py` | `M2_langgraph_orchestrator/ossoona_graph.py` | 60 分鐘 | 2.1-2.7 |
| 2.9 | 編寫 `tests/test_graph_topology.py` | `tests/test_graph_topology.py` | 30 分鐘 | 2.8 |
| 2.10 | 運行 Mock 管線 | 終端 | 10 分鐘 | 2.9 |

### 驗收標準

- [ ] `pytest tests/test_graph_topology.py -v` 全部通過
- [ ] Mock 管線成功遍歷所有 7 個 Node
- [ ] 條件邊（審查通過/不通過）正確路由
- [ ] 中斷恢復邏輯正確
- [ ] 每個 Node 的輸入/輸出符合 OssoonaState 契約

### 風險點

| 風險 | 概率 | 影響 | 應對 |
|------|------|------|------|
| LangGraph 版本兼容性 | 低 | 高 | 鎖定 `langgraph>=0.2.0` |
| Node 間狀態傳遞錯誤 | 中 | 高 | 每個 Node 輸出後打印 state 摘要 |
| 循環引用導致死鎖 | 低 | 高 | 設置 5 分鐘超時保護 |

---

## Sprint 3：M5 推演與審查 + 集成測試（第 7-10 天）

### 目標

實現商業指標計算和邏輯審查，完成端到端集成測試。

### 任務清單

| # | 任務 | 文件位置 | 預計耗時 | 依賴 |
|---|------|---------|---------|------|
| 3.1 | 編寫 `litellm_gateway.py` | `M5_analyst_auditor/litellm_gateway.py` | 30 分鐘 | Sprint 2 |
| 3.2 | 編寫 `analyst_module.py` | `M5_analyst_auditor/analyst_module.py` | 60 分鐘 | 3.1 |
| 3.3 | 編寫 `auditor_module.py` | `M5_analyst_auditor/auditor_module.py` | 60 分鐘 | 3.1 |
| 3.4 | 編寫 `tests/test_analyst.py` | `tests/test_analyst.py` | 30 分鐘 | 3.2 |
| 3.5 | 編寫 `tests/test_auditor.py` | `tests/test_auditor.py` | 30 分鐘 | 3.3 |
| 3.6 | 編寫 `tests/test_integration.py` | `tests/test_integration.py` | 60 分鐘 | 3.4, 3.5 |
| 3.7 | 編寫 `orchestrator/run_pipeline.py` | `orchestrator/run_pipeline.py` | 45 分鐘 | 3.6 |
| 3.8 | 運行完整集成測試 | 終端 | 30 分鐘 | 3.7 |
| 3.9 | 編寫 `tests/features/product_selection.feature` | `tests/features/product_selection.feature` | 20 分鐘 | 3.8 |
| 3.10 | 運行 BDD 驗收測試 | 終端 | 15 分鐘 | 3.9 |

### 驗收標準

- [ ] `pytest tests/test_analyst.py -v` 全部通過
- [ ] `pytest tests/test_auditor.py -v` 全部通過
- [ ] `pytest tests/test_integration.py -v` 全部通過
- [ ] 端到端管線可從需求輸入到報告輸出完整運行
- [ ] BDD 場景測試通過
- [ ] 報告文件（MD + PDF）正確生成

### 風險點

| 風險 | 概率 | 影響 | 應對 |
|------|------|------|------|
| DeepSeek API Key 無效 | 中 | 高 | 使用 Mock 模式測試，不依賴真實 API |
| 集成測試耗時過長 | 中 | 中 | 設置測試超時為 10 分鐘 |
| 報告生成格式錯誤 | 低 | 中 | 使用模板引擎確保格式一致性 |

---

## 5. 風險登記冊

| # | 風險描述 | 概率 | 影響 | 等級 | 應對策略 | 負責人 |
|---|---------|------|------|------|---------|--------|
| R1 | DeepSeek API 不可用 | 中 | 高 | **高** | 實現 Mock 模式，不依賴真實 API 進行測試 | Cline |
| R2 | 爬蟲被封禁 | 高 | 高 | **高** | 實現 IP 輪換 + Cookie 輪換 + 擬人化延遲 | Cline |
| R3 | 四庫容器資源競爭 | 中 | 中 | 中 | 設置容器內存限制，監控資源使用 | Cline |
| R4 | LangGraph 版本升級破壞兼容性 | 低 | 高 | 中 | 鎖定依賴版本，使用 `poetry.lock` | Cline |
| R5 | MP 節點離線 | 中 | 中 | 中 | 實現重試機制 + 飛書通知 | Cline |
| R6 | 數據量過大導致 MongoDB 性能下降 | 低 | 中 | 低 | 設置索引，定期歸檔 | Cline |
| R7 | 廠長無法提供 API Key | 中 | 高 | **高** | 使用 Mock 模式開發，最後一刻再配置 | 廠長 |
| R8 | 飛書 Webhook 配置失敗 | 低 | 低 | 低 | 降級為本地日誌輸出 | Cline |

---

## 6. 每日站會模板

### 每日 09:00 站會（Cline 自動生成）

```
## Ossoona V6 每日站會報告

**日期：** {date}
**Sprint：** {sprint_name}
**第 {day} 天 / 共 {total_days} 天**

### 昨日完成
- [ ] {task_1}
- [ ] {task_2}

### 今日計畫
- [ ] {task_3}
- [ ] {task_4}

### 阻塞項
- {blocker_1}（需要廠長協助）
- {blocker_2}

### 測試狀態
- 單元測試：{passed}/{total} ✅
- 集成測試：{passed}/{total} ✅
- BDD 測試：{passed}/{total} ✅

### 資源使用
- AP RAM：{used_gb}/{total_gb} GB
- GPU VRAM：{used_gb}/{total_gb} GB
- Docker 容器：{running}/{total} 運行中
```

### 站會規則

1. Cline 每天 09:00 自動生成站會報告
2. 廠長閱讀報告，在飛書回覆阻塞項
3. 站會不超過 5 分鐘
4. 阻塞項必須在當天 12:00 前解決
