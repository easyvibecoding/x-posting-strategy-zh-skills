# X 發文策略技能（中文版）

> 基於數據分析的 [Claude Code](https://claude.com/claude-code) 技能，協助撰寫高互動的 X (Twitter) 貼文、Thread 和產品公告。

## 這是什麼

一個 Claude Code 技能，根據 **403 篇 AI/Tech 策展貼文**的真實數據分析和 **109 篇 oEmbed vs fxtwitter 即時對比**，幫你產出優化過的 X 貼文。

## 核心功能

- **Thread 截斷規則** — 數據顯示 7-10 則 Thread 平均 25,037 讚（所有格式最高）
- **oEmbed 280 字元截斷警覺** — 31.2% 貼文在嵌入預覽中被截斷，技能確保核心訊息不被截掉
- **2026 演算法優化** — Grok AI 驅動排名、X Premium 影響、Reply 價值（= 150x Like）
- **模板** — 產品發布、文章分享、功能更新、重大公告
- **發布前檢查清單** — 涵蓋內容品質、格式、演算法、SEO
- **爬蟲友善寫作指南** — 優化 fxtwitter API 抓取和 X 搜尋

## 安裝

將技能目錄複製到 Claude Code skills 資料夾：

```bash
# Clone 此 repo
git clone https://github.com/easyvibecoding/x-posting-strategy-zh-skills.git

# 複製到 Claude Code skills 目錄
cp -r x-posting-strategy-zh-skills ~/.claude/skills/x-posting-strategy-zh
```

或手動建立 `~/.claude/skills/x-posting-strategy-zh/` 並將檔案複製進去。

## 使用方式

安裝後，當你向 Claude Code 提出以下需求時會自動啟用：

- 撰寫 X 貼文或 Thread
- 推廣專案或產品到 X
- 分享文章到 X
- 優化發文策略

也可以直接呼叫：

```
/x-posting-strategy-zh 產品 my-new-tool
/x-posting-strategy-zh 文章 https://blog.example.com/post
```

## 數據來源

| 指標 | 數值 |
|------|------|
| 分析策展貼文總數 | 403 |
| 即時對比活躍貼文 | 109 |
| 追蹤獨立作者 | 306 |
| 發現 oEmbed 截斷率 | 31.2% |
| 平台覆蓋 | 100% X/Twitter |

## 關鍵數據

| 發現 | 數據 |
|------|------|
| Thread vs 單則推文 | 按讚中位數 2.1 倍、觀看 3.5 倍 |
| 最佳 Thread 長度 | 7-10 則（平均 25,037 讚）|
| 最佳發文日 | 週一（7,449 讚 vs 週日 830）|
| 最佳發文時段 | UTC 18:00-21:00（台灣凌晨 2-5 點）|
| Reply 價值 | 150x Like |
| 影片 vs 純文字 | 10x 互動 |
| X Premium 加成 | 2-10x 觸及 |

## 檔案結構

```
x-posting-strategy-zh/
├── SKILL.md                    # 主技能檔（Claude Code 載入）
├── README.md                   # 本檔案
└── references/
    └── data-insights.md        # 完整數據分析參考
```

## 授權

MIT

## 作者

[EasyVibeCoding](https://easyvibecoding.app)
