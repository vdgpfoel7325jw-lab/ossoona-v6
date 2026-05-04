# Ossoona V6 任務全流程追蹤

> 版本：v1.0  
> 最後更新：2026-05-04  
> 本文件定義從任務布置到報告交付的逐環節輸入/輸出/負責 Agent/驗收標準/異常處理。

---

## 目錄

1. [全流程總覽](#1-全流程總覽)
2. [環節 1：需求輸入](#2-環節-1需求輸入)
3. [環節 2：規劃路由](#3-環節-2規劃路由)
4. [環節 3：數據採集](#4-環節-3數據採集)
5. [環節 4：數據清洗](#5-環節-4數據清洗)
6. [環節 5：商業推演](#6-環節-5商業推演)
7. [環節 6：邏輯審查](#7-環節-6邏輯審查)
8. [環節 7：人機審批](#8-環節-7人機審批)
9. [環節 8：報告生成](#9-環節-8報告生成)
10. [環節 9：交付與通知](#10-環節-9交付與通知)
11. [異常處理矩陣](#11-異常處理矩陣)
12. [狀態轉移圖](#12-狀態轉移圖)

---

## 1. 全流程總覽

```
用戶需求
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Orchestrator（指揮官）                                       │
│  1. 接收自然語言需求                                           │
│  2. 調用 DeepSeek 轉換為 JSON 任務清單                         │
│  3. 寫入 task_ledger 表                                       │
│  4. 調用 LangGraph 啟動管線                                    │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│ Planner  │──▶│ Scraper  │──▶│ Cleaner  │──▶│ Analyst  │──▶│ Auditor  │──▶│ Reporter │──▶│  Deliver │
│ (規劃)   │   │ (採集)   │   │ (清洗)   │   │ (推演)   │   │ (審查)   │   │ (報告)   │   │ (交付)   │
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
                                                                    │
                                                                    ▼
                                                              ┌──────────────┐
                                                              │  Interrupt   │
                                                              │  (人機中斷)   │
                                                              └──────────────┘
```

---

## 2. 環節 1：需求輸入

### 2.1 輸入

| 字段 | 類型 | 示例 | 說明 |
|------|------|------|------|
| 自然語言需求 | 文本 | "幫我調研無糖茶品類，重點看小紅書和淘寶，過去6個月的數據" | 人類直接輸入 |
| 任務類型 | 枚舉 | `product_selection` | 由 Orchestrator 自動識別 |
| 場景標籤 | 枚舉 | `[電商]` | 由 Orchestrator 自動識別 |

### 2.2 處理邏輯

Orchestrator 調用 DeepSeek API，使用以下 Prompt 將自然語言轉換為 JSON：

```
你是一個任務規劃專家。請將用戶的自然語言需求轉換為結構化 JSON 任務清單。

用戶需求：{user_input}

請輸出以下 JSON 格式：
{
  "task_type": "product_selection | site_selection | industry_research | public_info",
  "scene_tag": "[電商] | [堂食] | [內容] | [行業]",
  "target_keywords": ["關鍵詞1", "關鍵詞2"],
  "data_source_platforms": ["xiaohongshu", "taobao"],
  "time_range": "過去6個月",
  "output_format": "md | pdf | both"
}
```

### 2.3 輸出

寫入 `task_ledger` 表的記錄：

```json
{
  "task_id": "uuid-xxxx",
  "task_type": "product_selection",
  "status": "pending",
  "state_snapshot": { /* 初始 OssoonaState */ },
  "created_at": "2026-05-15T10:00:00Z"
}
```

### 2.4 驗收標準

- [ ] JSON 格式正確，可被 `json.loads()` 解析
- [ ] `task_type` 屬於枚舉值之一
- [ ] `target_keywords` 不為空列表
- [ ] `data_source_platforms` 不為空列表

### 2.5 異常處理

| 異常 | 處理方式 |
|------|---------|
| DeepSeek API 超時 | 重試 3 次，每次間隔 2 秒 |
| JSON 解析失敗 | 重新調用 DeepSeek，要求只輸出 JSON |
| 關鍵詞為空 | 返回錯誤給用戶：「請提供至少一個搜索關鍵詞」 |

---

## 3. 環節 2：規劃路由

### 3.1 輸入

`OssoonaState` 字典（來自 Orchestrator 初始化）。

### 3.2 處理邏輯

`node_planner` 根據 `target_keywords` 和 `data_source_platforms` 生成採集路由表：

```python
def node_planner(state: OssoonaState) -> OssoonaState:
    """規劃 Agent：生成採集路由表"""
    
    # 1. 根據 data_source_platforms 確定爬蟲策略
    # 2. 根據 time_range 確定採集深度
    # 3. 生成路由表寫入 state
    
    route_table = {
        "xiaohongshu": {
            "search_url": "https://www.xiaohongshu.com/search_result",
            "keywords": state["target_keywords"],
            "max_pages": 5,
            "crawl_delay": 3.0,  # 秒
        },
        "taobao": {
            "search_url": "https://s.taobao.com/search",
            "keywords": state["target_keywords"],
            "max_pages": 3,
            "crawl_delay": 5.0,
        }
    }
    
    state["route_table"] = route_table  # 擴展字段
    state["current_step"] = "node_planner"
    state["status"] = "running"
    
    return state
```

### 3.3 輸出

更新後的 `OssoonaState`，包含 `route_table` 字段。

### 3.4 驗收標準

- [ ] 路由表包含每個平台的搜索 URL
- [ ] 每個平台配置了合理的 `crawl_delay`（不小於 2 秒）
- [ ] `max_pages` 不超過 10（防止無限爬取）

### 3.5 異常處理

| 異常 | 處理方式 |
|------|---------|
| 平台不在支持列表中 | 跳過該平台，記錄 warning |
| 關鍵詞過長 | 自動截斷至 50 個字符 |

---

## 4. 環節 3：數據採集

### 4.1 輸入

`OssoonaState`（含 `route_table`）。

### 4.2 處理邏輯

`node_slow_scraper` 通過 HTTP 調用 MP 上的爬蟲服務：

```python
import requests

def node_slow_scraper(state: OssoonaState) -> OssoonaState:
    """調度 MP 爬蟲執行採集"""
    
    mp_host = config["network"]["mp_node"]["host"]
    mp_port = config["network"]["mp_node"]["port"]
    mp_api_key = config["network"]["mp_node"]["api_key"]
    
    for platform, route in state["route_table"].items():
        try:
            response = requests.post(
                f"http://{mp_host}:{mp_port}/api/scrape",
                json={
                    "task_id": state["task_id"],
                    "platform": platform,
                    "keywords": route["keywords"],
                    "max_pages": route["max_pages"],
                    "crawl_delay": route["crawl_delay"],
                },
                headers={"X-API-Key": mp_api_key},
                timeout=300  # 5 分鐘超時
            )
            if response.status_code == 200:
                result = response.json()
                state["raw_mongo_ids"].extend(result.get("mongo_ids", []))
                state["data_source_platforms"].append(platform)
        except requests.Timeout:
            state["error_logs"].append({
                "node": "node_slow_scraper",
                "error_type": "timeout",
                "message": f"爬取 {platform} 超時",
                "retry_count": 0
            })
    
    state["current_step"] = "node_slow_scraper"
    return state
```

### 4.3 MP 爬蟲服務接口

**端點：** `POST /api/scrape`

**請求體：**
```json
{
  "task_id": "uuid-xxxx",
  "platform": "xiaohongshu",
  "keywords": ["無糖茶", "草莓"],
  "max_pages": 5,
  "crawl_delay": 3.0
}
```

**響應體：**
```json
{
  "status": "success",
  "mongo_ids": ["ObjectId(...)", "ObjectId(...)"],
  "total_items": 150,
  "duration_seconds": 45.2
}
```

### 4.4 爬蟲行為規範

1. **擬人化延遲**：每次請求間隔 2-5 秒（隨機）
2. **動態 IP**：每 10 次請求切換一次代理 IP
3. **Cookie 輪換**：每 50 次請求更換一次 Cookie
4. **驗證碼檢測**：檢測到驗證碼時自動掛起，通過飛書通知用戶
5. **數據寫入**：原始數據直接寫入 MongoDB，不經清洗

### 4.5 驗收標準

- [ ] 爬蟲成功寫入 MongoDB，返回 `mongo_ids`
- [ ] 爬蟲日誌記錄每次請求的 URL、狀態碼、耗時
- [ ] 爬蟲在遇到 403/429 時自動切換 IP
- [ ] 爬蟲在 5 分鐘內未完成時拋出 Timeout

### 4.6 異常處理

| 異常 | 處理方式 |
|------|---------|
| 目標平台返回 403 | 切換 IP + Cookie，重試 3 次 |
| 目標平台返回 429 | 等待 60 秒後重試 |
| 驗證碼頁面 | 掛起任務，飛書通知用戶 |
| MP 服務不可用 | 重試 3 次，每次間隔 10 秒 |
| 爬蟲 5 分鐘超時 | 記錄錯誤，跳過該平台 |

---

## 5. 環節 4：數據清洗

### 5.1 輸入

`OssoonaState`（含 `raw_mongo_ids`）。

### 5.2 處理邏輯

`node_cleaner` 通過 HTTP 調用 MP 上的清洗服務：

```python
def node_cleaner(state: OssoonaState) -> OssoonaState:
    """調度 MP 清洗模塊"""
    
    mp_host = config["network"]["mp_node"]["host"]
    mp_port = config["network"]["mp_node"]["port"]
    
    response = requests.post(
        f"http://{mp_host}:{mp_port}/api/clean",
        json={
            "task_id": state["task_id"],
            "mongo_ids": state["raw_mongo_ids"],
        },
        timeout=600  # 10 分鐘超時
    )
    
    if response.status_code == 200:
        result = response.json()
        state["cleaned_pg_ids"] = result.get("pg_ids", [])
    
    state["current_step"] = "node_cleaner"
    return state
```

### 5.3 MP 清洗服務接口

**端點：** `POST /api/clean`

**請求體：**
```json
{
  "task_id": "uuid-xxxx",
  "mongo_ids": ["ObjectId(...)", "ObjectId(...)"]
}
```

**響應體：**
```json
{
  "status": "success",
  "pg_ids": ["uuid-1", "uuid-2"],
  "total_cleaned": 150,
  "quality_scores": {
    "avg": 0.92,
    "min": 0.45,
    "max": 0.99
  }
}
```

### 5.4 清洗邏輯

1. **文本清洗**：去除 HTML 標籤、特殊字符、重複空格
2. **PII 脫敏**：用戶名、手機號、郵箱 → `***`
3. **情感分析**：調用 Ollama Qwen2.5:7B 判斷情感極性
4. **實體提取**：提取產品名、品牌名、痛點關鍵詞
5. **質量評分**：基於文本長度、完整性、可讀性計算 0-1 分數
6. **寫入 PostgreSQL**：寫入 `cleaned_data` 表

### 5.5 驗收標準

- [ ] 清洗後的文本不包含 HTML 標籤
- [ ] PII 字段已脫敏（`***`）
- [ ] `sentiment` 字段為 `positive | negative | neutral` 之一
- [ ] `quality_score` 在 0-1 範圍內
- [ ] 所有記錄成功寫入 PostgreSQL

### 5.6 異常處理

| 異常 | 處理方式 |
|------|---------|
| Ollama 服務不可用 | 使用規則引擎（正則表達式）降級清洗 |
| 單條記錄清洗失敗 | 跳過該記錄，記錄 error log |
| PostgreSQL 寫入失敗 | 重試 3 次，每次間隔 2 秒 |

---

## 6. 環節 5：商業推演

### 6.1 輸入

`OssoonaState`（含 `cleaned_pg_ids`）。

### 6.2 處理邏輯

`node_analyst` 調用 DeepSeek API 計算商業指標：

```python
def node_analyst(state: OssoonaState) -> OssoonaState:
    """商業推演 Agent：計算商業指標"""
    
    # 1. 從 PostgreSQL 讀取清洗後的數據
    # 2. 構建 DeepSeek Prompt
    # 3. 調用 DeepSeek 計算指標
    # 4. 解析結果寫入 state["business_insights"]
    
    prompt = f"""
    你是一個商業分析專家。以下是關於「{state['target_keywords']}」的市場調研數據。
    
    請分析並輸出以下 JSON 格式的商業指標：
    {{
        "sales_growth_rate": float,      # 銷售增長率（0-1）
        "market_penetration": float,     # 市場滲透率（0-1）
        "gross_margin_estimate": float,  # 毛利空間估算（0-1）
        "pain_point_mentions": {{}},      # 核心痛點提及率
        "competitor_landscape": [],       # 競品格局
        "trend_timeline": []             # 時間序列趨勢
    }}
    
    數據摘要：
    {data_summary}
    """
    
    # 調用 DeepSeek
    response = litellm_gateway.call_with_retry(
        messages=[{"role": "user", "content": prompt}]
    )
    
    # 解析 JSON
    insights = json.loads(response)
    state["business_insights"] = insights
    state["current_step"] = "node_analyst"
    
    return state
```

### 6.3 商業指標定義

| 指標 | 計算方式 | 範圍 | 說明 |
|------|---------|------|------|
| 銷售增長率 | (本期銷售額 - 上期銷售額) / 上期銷售額 | -1 ~ +∞ | 負值表示下降 |
| 市場滲透率 | 提及該產品的用戶數 / 總用戶數 | 0-1 | 基於社交聲量估算 |
| 毛利空間估算 | (均價 - 估算成本) / 均價 | 0-1 | 基於公開價格數據估算 |
| 核心痛點提及率 | 提及該痛點的評論數 / 總評論數 | 0-1 | 每個痛點獨立計算 |
| 競品數量 | 活躍競品品牌數 | 整數 | 基於品牌提及 |
| 平均評分 | 所有評論評分的平均值 | 1-5 | 基於平台評分數據 |

### 6.4 驗收標準

- [ ] 所有指標值在合理範圍內
- [ ] JSON 格式正確
- [ ] `pain_point_mentions` 不為空字典
- [ ] `trend_timeline` 包含至少 3 個時間點

### 6.5 異常處理

| 異常 | 處理方式 |
|------|---------|
| DeepSeek API 超時 | 重試 3 次，每次間隔 2 秒 |
| JSON 解析失敗 | 重新調用 DeepSeek，要求只輸出 JSON |
| 數據量不足 | 返回「數據不足以計算該指標」 |

---

## 7. 環節 6：邏輯審查

### 7.1 輸入

`OssoonaState`（含 `business_insights`）。

### 7.2 處理邏輯

`node_auditor` 執行三角辯論審查：

```python
def node_auditor(state: OssoonaState) -> OssoonaState:
    """審查 Agent：三角辯論邏輯審查"""
    
    # 正方：基於電商數據的結論
    pro_side = f"電商數據顯示銷售增長率為 {state['business_insights']['sales_growth_rate']}"
    
    # 反方：基於社交聲量數據的結論
    con_side = f"社交聲量數據顯示提及量變化趨勢..."
    
    # 法官：比對兩方結論
    judge_prompt = f"""
    你是一個邏輯審查專家。請比對以下兩組數據的結論，找出矛盾點：
    
    正方（電商數據）：{pro_side}
    反方（社交聲量）：{con_side}
    
    請輸出 JSON：
    {{
        "conflicts": ["矛盾點1", "矛盾點2"],
        "risk_level": "low | medium | high",
        "passed": true | false
    }}
    """
    
    response = litellm_gateway.call_with_retry(
        messages=[{"role": "user", "content": judge_prompt}]
    )
    
    audit_result = json.loads(response)
    state["audit_conflicts"] = audit_result["conflicts"]
    state["audit_risk_level"] = audit_result["risk_level"]
    state["current_step"] = "node_auditor"
    
    return state
```

### 7.3 審查規則

| 規則 | 說明 |
|------|------|
| 數據源一致性 | 不同平台的數據趨勢是否一致 |
| 時間序列合理性 | 增長/下降趨勢是否符合季節性規律 |
| 樣本量充足性 | 結論是否基於足夠的樣本量 |
| 極端值檢測 | 是否存在異常的極高/極低值 |
| 因果關係謬誤 | 相關性是否被誤解為因果關係 |

### 7.4 驗收標準

- [ ] 審查結果包含至少 0 個矛盾點（0 個 = 通過）
- [ ] `risk_level` 為 `low | medium | high` 之一
- [ ] 矛盾點描述清晰，可被人類理解

### 7.5 異常處理

| 異常 | 處理方式 |
|------|---------|
| DeepSeek API 超時 | 重試 3 次 |
| 審查結果為空 | 設置 `risk_level = "low"`，`conflicts = []` |

---

## 8. 環節 7：人機審批

### 8.1 觸發條件

當 `node_auditor` 發現矛盾點（`audit_conflicts` 不為空）時，流程自動路由到 `node_sentinel_interrupt`。

### 8.2 處理邏輯

```python
def node_sentinel_interrupt(state: OssoonaState) -> OssoonaState:
    """中斷節點：等待人工審批"""
    
    state["status"] = "suspended_for_approval"
    state["human_approval_required"] = True
    state["human_approval_status"] = "pending"
    state["current_step"] = "node_sentinel_interrupt"
    
    # 通過飛書通知用戶
    feishu_notifier.send_card(
        title="🔍 審查發現矛盾點，需要人工審批",
        content=f"""
        任務 ID：{state['task_id']}
        矛盾點：{state['audit_conflicts']}
        風險等級：{state['audit_risk_level']}
        
        請在飛書回覆：
        - "批准" → 繼續生成報告
        - "拒絕" → 終止任務
        """
    )
    
    return state
```

### 8.3 用戶操作

| 用戶回覆 | 系統行為 |
|---------|---------|
| "批准" 或 "approved" | `human_approval_status = "approved"`，流程繼續到 `node_reporter` |
| "拒絕" 或 "rejected" | `human_approval_status = "rejected"`，流程終止 |
| 其他回覆 | 忽略，等待有效回覆 |
| 24 小時無回覆 | 自動批准（超時默認通過） |

### 8.4 驗收標準

- [ ] 飛書通知成功發送
- [ ] 用戶回覆被正確解析
- [ ] 超時自動批准機制生效

---

## 9. 環節 8：報告生成

### 9.1 輸入

`OssoonaState`（含 `business_insights` 和 `audit_conflicts`）。

### 9.2 處理邏輯

`node_reporter` 生成 MD + PDF 報告：

```python
def node_reporter(state: OssoonaState) -> OssoonaState:
    """報告 Agent：生成 MD + PDF 報告"""
    
    # 1. 構建報告內容
    report_content = build_report_markdown(state)
    
    # 2. 寫入 MD 文件
    md_path = f"reports/{state['task_id']}_report.md"
    with open(md_path, "w", encoding="utf-8") as f:
        f.write(report_content)
    
    # 3. 轉換為 PDF
    pdf_path = md_path.replace(".md", ".pdf")
    convert_md_to_pdf(md_path, pdf_path)
    
    # 4. 更新狀態
    state["final_report_md_path"] = md_path
    state["final_report_pdf_path"] = pdf_path
    state["status"] = "completed"
    state["current_step"] = "node_reporter"
    
    return state
```

### 9.3 報告模板

```markdown
# Ossoona V6 情報分析報告

**任務 ID：** {task_id}
**生成時間：** {timestamp}
**任務類型：** {task_type}
**場景標籤：** {scene_tag}
**目標關鍵詞：** {keywords}

---

## 1. 執行摘要

{summary}

---

## 2. 核心指標

| 指標 | 值 | 說明 |
|------|-----|------|
| 銷售增長率 | {sales_growth_rate} | 過去6個月 |
| 市場滲透率 | {market_penetration} | 基於社交聲量 |
| 毛利空間估算 | {gross_margin_estimate} | 基於公開價格 |
| 活躍競品數 | {competitor_count} | 品牌級別 |

---

## 3. 核心痛點分析

{pain_point_analysis}

---

## 4. 競品格局

{competitor_landscape}

---

## 5. 時間序列趨勢

{trend_chart}

---

## 6. 審查結果

**風險等級：** {risk_level}
**矛盾點：** {conflicts}

---

## 7. 免責聲明

本報告基於公開數據分析生成，僅供參考。
```

### 9.4 驗收標準

- [ ] MD 文件格式正確，可被 AI 閱讀
- [ ] PDF 文件格式正確，可被人類閱讀
- [ ] 報告包含所有 7 個章節
- [ ] 圖表（pyecharts）正確渲染

### 9.5 異常處理

| 異常 | 處理方式 |
|------|---------|
| MD 轉 PDF 失敗 | 只輸出 MD 文件，記錄 error log |
| 圖表渲染失敗 | 跳過圖表，輸出純文本報告 |

---

## 10. 環節 9：交付與通知

### 10.1 處理邏輯

```python
def deliver_report(state: OssoonaState):
    """交付報告：通過飛書發送給用戶"""
    
    feishu_notifier.send_file(
        file_path=state["final_report_pdf_path"],
        title=f"📊 {state['task_type']} 分析報告已完成"
    )
    
    # 更新 task_ledger 狀態
    update_task_ledger(state["task_id"], {
        "status": "completed",
        "report_md_path": state["final_report_md_path"],
        "report_pdf_path": state["final_report_pdf_path"],
    })
```

### 10.2 飛書通知格式

```
📊 情報分析報告已完成
━━━━━━━━━━━━━━━━━━
📌 任務 ID: uuid-xxxx
📂 類型: 商品選品
🔑 關鍵詞: 無糖茶, 草莓
📈 風險等級: low
━━━━━━━━━━━━━━━━━━
📎 附件: 報告 PDF
```

---

## 11. 異常處理矩陣

| 異常場景 | 檢測方式 | 自動處理 | 人工介入 |
|---------|---------|---------|---------|
| DeepSeek API 不可用 | 連續 3 次超時 | 等待 30 秒後重試 | 飛書通知 |
| MP 節點離線 | HTTP 連接失敗 | 重試 3 次，每次間隔 10 秒 | 飛書通知 |
| 爬蟲被封禁 | 返回 403/429 | 切換 IP + Cookie | 飛書通知 |
| 數據量為 0 | MongoDB 查詢結果為空 | 跳過推演，直接生成「無數據」報告 | 飛書通知 |
| Ollama 服務不可用 | HTTP 連接失敗 | 降級為規則引擎清洗 | 記錄 error log |
| PostgreSQL 連接失敗 | 數據庫連接異常 | 重試 3 次 | 飛書通知 |
| 5 分鐘 Node 超時 | LangGraph TimeoutException | 自動流轉到 sentinel_interrupt | 飛書通知 |
| 3 次連續報錯 | error_logs 計數 | 自動掛起任務 | 飛書通知 |

---

## 12. 狀態轉移圖

```
                ┌──────────┐
                │  pending  │
                └────┬─────┘
                     │ Orchestrator 啟動
                     ▼
                ┌──────────┐
         ┌─────│  running  │◀────────────────────┐
         │     └────┬─────┘                      │
         │          │                            │
         │          ▼                            │
         │    ┌──────────┐                       │
         │    │ planner  │                       │
         │    └────┬─────┘                       │
         │         │                             │
         │         ▼                             │
         │    ┌──────────┐                       │
         │    │ scraper  │── 超時/報錯 ──┐       │
         │    └────┬─────┘               │       │
         │         │                     │       │
         │         ▼                     │       │
         │    ┌──────────┐               │       │
         │    │ cleaner  │── 超時/報錯 ──┤       │
         │    └────┬─────┘               │       │
         │         │                     │       │
         │         ▼                     │       │
         │    ┌──────────┐               │       │
         │    │ analyst  │── 超時/報錯 ──┤       │
         │    └────┬─────┘               │       │
         │         │                     │       │
         │         ▼                     │       │
         │    ┌──────────┐               │       │
         │    │ auditor  │── 超時/報錯 ──┤       │
         │    └────┬─────┘               │       │
         │         │                     │       │
         │    ┌────┴────┐                │       │
         │    │         │                │       │
         │    ▼         ▼                │       │
         │ ┌──────┐ ┌──────────┐         │       │
         │ │report│ │ interrupt│◀────────┘       │
         │ └──┬───┘ └────┬─────┘                 │
         │    │          │                       │
         │    │     ┌────┴────┐                  │
         │    │     │         │                  │
         │    │     ▼         ▼                  │
         │    │  ┌──────┐ ┌────────┐             │
         │    │  │report│ │  END   │             │
         │    │  └──┬───┘ └────────┘             │
         │    │     │                            │
         │    ▼     ▼                            │
         │  ┌──────────┐                         │
         │  │completed │                         │
         │  └──────────┘                         │
         │                                       │
         └────── 異常恢復後重新運行 ──────────────┘
```
