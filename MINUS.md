#
1. **原理** : 比較兩個查詢結果並回傳[**相異列**<u>是第一查詢結果不存在第二查詢結果</u>]()
2. **條件限制** : 與UNION一樣，

```sql
SELECT select_list1 
FROM table_name1
MINUS 
SELECT select_list2 
FROM table_name2;  # 最後結果回傳select_list1 - select_list2
```