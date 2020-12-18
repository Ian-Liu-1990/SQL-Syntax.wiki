# UNION
* **原理** : MySQL UNION允許您[**將兩個或多個查詢結果集組合為一個結果集。**]()
* **２條基本規則** : 
    1. 行的[<u>**數目與順序**</u>]()[雖然行在資料庫中沒有順序，]()但使用者自訂順序在全部的SELECT中必須都一樣
    2. 行的[<u>**資料型別**</u>]()必須都一樣

```sql
SELECT column_list
UNION [DISTINCT | ALL] # 預設為DISTINCT
SELECT column_list
UNION [DISTINCT | ALL] #
SELECT column_list
```