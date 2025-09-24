好 👍 我幫你設計一個 **同一個案例逐步展示 1NF → 2NF → 3NF** 的範例，這樣放到 GitHub Wiki 很清楚，像教學文件一樣。以下用「學生選課系統」來示範：

---

# 正規化範例：學生選課系統

## 第一正規化 (1NF)

**規則**：資料表中的每個欄位必須是「不可再分割」的原子值。

### ❌ 未符合 1NF

```sql
CREATE TABLE 選課資料 (
    學生編號 INT,
    學生姓名 VARCHAR(50),
    課程清單 VARCHAR(255),   -- "數學, 英文, 物理"
    成績清單 VARCHAR(255)    -- "90, 85, 70"
);
```

問題：

* `課程清單` 和 `成績清單` 存放了多個值，違反 1NF。

### ✅ 符合 1NF

```sql
CREATE TABLE 選課資料 (
    學生編號 INT,
    學生姓名 VARCHAR(50),
    課程名稱 VARCHAR(100),
    成績 INT
);
```

改成一列只代表一門課程的選課紀錄。

---

## 第二正規化 (2NF)

**規則**：必須先符合 1NF，且 **所有非主鍵欄位要完全依賴主鍵**，不能只依賴部分主鍵。

### ❌ 未符合 2NF

```sql
CREATE TABLE 選課資料 (
    學生編號 INT,
    課程編號 INT,
    學生姓名 VARCHAR(50),  -- 只依賴學生編號
    課程名稱 VARCHAR(100), -- 只依賴課程編號
    成績 INT,
    PRIMARY KEY (學生編號, 課程編號)
);
```

問題：

* `學生姓名` 只依賴 **學生編號**。
* `課程名稱` 只依賴 **課程編號**。
* 造成部分依賴，違反 2NF。

### ✅ 符合 2NF

拆成三張表：

```sql
CREATE TABLE 學生 (
    學生編號 INT PRIMARY KEY,
    學生姓名 VARCHAR(50)
);

CREATE TABLE 課程 (
    課程編號 INT PRIMARY KEY,
    課程名稱 VARCHAR(100)
);

CREATE TABLE 選課 (
    學生編號 INT,
    課程編號 INT,
    成績 INT,
    PRIMARY KEY (學生編號, 課程編號),
    FOREIGN KEY (學生編號) REFERENCES 學生(學生編號),
    FOREIGN KEY (課程編號) REFERENCES 課程(課程編號)
);
```

---

## 第三正規化 (3NF)

**規則**：必須先符合 2NF，且 **非主鍵欄位不可相依於其他非主鍵欄位**（消除傳遞依賴）。

### ❌ 未符合 3NF

```sql
CREATE TABLE 課程 (
    課程編號 INT PRIMARY KEY,
    課程名稱 VARCHAR(100),
    系所編號 INT,
    系所名稱 VARCHAR(100)  -- 依賴系所編號，而非課程編號
);
```

問題：

* `系所名稱` 依賴 `系所編號`，不是直接依賴主鍵 `課程編號`，違反 3NF。

### ✅ 符合 3NF

```sql
CREATE TABLE 系所 (
    系所編號 INT PRIMARY KEY,
    系所名稱 VARCHAR(100)
);

CREATE TABLE 課程 (
    課程編號 INT PRIMARY KEY,
    課程名稱 VARCHAR(100),
    系所編號 INT,
    FOREIGN KEY (系所編號) REFERENCES 系所(系所編號)
);
```

---

## 整體結構 (符合 3NF)

```sql
學生(學生編號 PK, 學生姓名)

系所(系所編號 PK, 系所名稱)

課程(課程編號 PK, 課程名稱, 系所編號 FK)

選課(學生編號 PK/FK, 課程編號 PK/FK, 成績)
```

這樣就從 **1NF → 2NF → 3NF** 完整示範了選課系統的設計過程。

---

要不要我幫你把這一份內容整理成 **GitHub Wiki 專用的 Markdown 版**，含目錄跟段落連結，直接 copy-paste 就能用？
