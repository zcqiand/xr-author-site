---
slug: postgresql-learning-roadmap
lang: zh-tw
title: "2026 年怎麼學 PostgreSQL：寫給開發者的路線圖"
description: "分階段學 PostgreSQL 的路線圖——從 SQL 基本功到索引、交易與查詢計畫，再到備份、複製與生產維運，每階段附過關標準與書籍推薦。"
relatedBooks: ["postgresql", "spring-boot"]
---

2026 年，新專案預設選的資料庫大多是 PostgreSQL——AI 編碼工具也都預設你已經懂它。把 PostgreSQL 學紮實的應用開發者，排查問題更快、設計的資料表結構更好、後端面試也更從容。這條路線圖寫給應用開發者而非準 DBA，但結尾正好接上真實維運的門檻。

## 階段一 — 超出教學水平的 SQL（2〜3 週）

多數開發者會基本 `SELECT` 就停了。補上這一段：

- 各類連接（JOIN）——以及*什麼場景*該用哪一種。
- 聚合與 `GROUP BY`、視窗函式（`OVER`、`PARTITION BY`）、CTE。
- `INSERT ... ON CONFLICT`、`RETURNING` 等能簡化應用程式碼的 Postgres 特色語法。
- 資料型別：`NUMERIC` 與 `FLOAT`、`TIMESTAMPTZ` 與 `TIMESTAMP`、`JSONB`、陣列。

過關標準：給定資料表結構和業務問題，你能直接寫出查詢，不用猜。

## 階段二 — 設計：模式、約束與完整性（2〜3 週）

- 預設正規化，反正規化是經過權衡的決定。
- 約束即文件：`FOREIGN KEY`、`CHECK`、`UNIQUE`、`NOT NULL`——讓資料庫強制執行應用層會忘記的規則。
- 索引：B-tree 基礎、複合索引與欄位順序、部分索引與覆蓋索引，以及為什麼 `EXPLAIN ANALYZE` 是唯一算數的意見。

## 階段三 — 交易與並行（2〜3 週）

這一階段區分「會*用* PostgreSQL」和「*懂* PostgreSQL」：

- ACID 與隔離等級——`READ COMMITTED` 到底允許什麼，什麼時候值得上 `SERIALIZABLE`。
- 鎖：資料列鎖、死鎖、`SELECT ... FOR UPDATE`。
- 從資料庫視角看 N+1 問題與連線池。

[PostgreSQL 開發者實戰](/zh-tw/books/postgresql/)正是按這個順序覆蓋階段一〜三，最後以兩個完整專案收尾——是支撐真實應用的資料庫，不是孤立練習題。

## 階段四 — 維運素養（1〜2 週入門，持續累積）

你不需要成為 DBA，但要能和 DBA 對上話：

- 備份與還原：`pg_dump`、`pg_basebackup`、時間點復原的概念。
- 複製基礎：串流複製、主備架構、故障轉移意味著什麼。
- 監控入門：慢查詢日誌、`pg_stat_statements`、資料表膨脹。

## 和應用技術棧配合著學

孤立學的資料庫會蒸發。無論後端用什麼語言——Java、Python、Go、Ruby——都要親手做一個真實專案：*你*來負責資料表結構、遷移和查詢。走 JVM 路線的話，[Spring Boot 從入門到專案實踐](/zh-tw/books/spring-boot/)是最自然的搭檔：在 PostgreSQL 上教 Spring Data JPA，並把 ORM 的邊界講明——讓你知道什麼時候該下探到 SQL，而不是跟抽象較勁。

## 常見錯誤

- **只用圖形客戶端。** 學會 `psql`——它無所不在，每朵雲的控制台裡都有。
- **把索引當萬能藥。** 每個索引加速一些讀取，同時拖慢每一次寫入。
- **跳過 `EXPLAIN ANALYZE`。** 不測量就最佳化，全是玄學。

2026 年最快的入門方式：一本紮實的書、一個真實專案、一個從第一天就跑著的 PostgreSQL 實例。[從這裡開始](/zh-tw/books/postgresql/)。
