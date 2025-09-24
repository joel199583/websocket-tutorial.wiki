## 索引優化

### 常用索引

* **B-Tree Index**（預設）：適用於 `=`、`<`、`>`、`BETWEEN`。
* **Hash Index**：只適用於等值查詢 (`=`)，速度比 B-Tree 在大量等值查詢下更快。
* **GIN / GiST Index**：適用於全文檢索、JSONB、陣列查詢。
* **BRIN Index**：大表按範圍查詢，佔用空間小。

### 索引策略

* 避免在高頻更新欄位建立索引，會降低寫入效能。
* 結合 **部分索引 (Partial Index)**，只對常用查詢範圍建索引。

```sql
CREATE INDEX idx_active_users ON users(id) WHERE status='active';
```

* 使用 **多欄位索引 (Composite Index)**，注意查詢順序。

```sql
CREATE INDEX idx_user_city_age ON users(city, age);
```

---

## 查詢優化

* 使用 `EXPLAIN` / `EXPLAIN ANALYZE` 檢查查詢計畫。
* 善用 `CTE` (WITH) 或子查詢，但對大量資料，避免不必要的 Materialization。
* 適度使用 **LIMIT / OFFSET**，對大表分頁，推薦使用索引或 keyset 分頁。
* 避免 `SELECT *`，只抓必要欄位。

---

## 表結構與資料分區

### 分區表 (Partitioning)

* 適合大表按時間或範圍分區，提升查詢效能。

```sql
CREATE TABLE sales (
    sale_id serial,
    sale_date date,
    amount numeric
) PARTITION BY RANGE (sale_date);

CREATE TABLE sales_2025 PARTITION OF sales
    FOR VALUES FROM ('2025-01-01') TO ('2025-12-31');
```

### 使用 Foreign Data Wrapper

* 對跨資料庫或外部資料做查詢，減少本地 join 的壓力。

---

## 配置與資源調整

### 記憶體設定

* `shared_buffers`：PostgreSQL 用來快取表和索引。建議 25–40% RAM。
* `work_mem`：每個排序 / hash join 使用的記憶體，適度調整可加快大型查詢。
* `maintenance_work_mem`：重建索引、VACUUM FULL 等操作的內存。

### autovacuum 與表膨脹

* 開啟 `autovacuum` 避免表膨脹 (bloat)。
* 定期 `VACUUM ANALYZE`，保持統計資訊準確，查詢計畫合理。

---

## 特殊資料型態優化

* **JSONB**：使用 GIN 索引做快速查詢。

```sql
CREATE INDEX idx_data_jsonb ON my_table USING gin(data);
```

* **陣列(Array)**：可用 GIN 索引做包含查詢。
* **ENUM**：比 VARCHAR 節省空間與比較效能。

---

## 查詢快取與物化檢視

* **Materialized View**

```sql
CREATE MATERIALIZED VIEW mv_sales AS
SELECT region, SUM(amount) AS total
FROM sales
GROUP BY region;
```

* 可定期 `REFRESH MATERIALIZED VIEW`，降低即時計算成本。

---

## 並行查詢 (Parallel Query)

* PostgreSQL 9.6+ 支援 parallel query，可用於大表聚合、排序。
* 可透過 `max_parallel_workers_per_gather` 調整平行度。

---

## 其他技巧

* 使用 `EXISTS` 代替 `IN`，提升大量資料子查詢效能。
* 善用 **CTID** 做快速定位（行級操作）。
* 使用 `UNLOGGED TABLE` 減少 WAL 日誌，適合臨時表或快取表。

---
