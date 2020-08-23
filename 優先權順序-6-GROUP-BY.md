## GROUP BY
### 群組化
* **定義** : SELECT會[先進行合併處理，再結束條件篩選後，才會進行群組化與聚集函數]()

```SQL
SELECT column_name_1(s), column_name_2(s), column_name_3(s), column_name_4(s)
FROM table_name
WHERE condition
GROUP BY column_name_1(s), column_name_2(s), column_name_3(s), column_name_4(s)...
ORDER BY column_name(s);
```