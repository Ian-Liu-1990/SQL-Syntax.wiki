## 連接子查詢
1. 布林運算元return "真"或"假"
2. 只要有至少1條即回傳"真"
3. 只要碰到一條符合條件的即暫停，增加搜尋效率

```SQL
SELECT 
    select_list
FROM
    a_table
WHERE
    [NOT] EXISTS(subquery);
```

## 判斷表單存在避免重複