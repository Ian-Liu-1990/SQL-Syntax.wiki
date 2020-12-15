1. 在欄位中，依據條件"選擇"要輸出的結果
```sql
SELECT colum_1,
       CASE '自訂欄為名稱'
           WHEN condition_1 THEN result
           WHEN condition_2 THEN result
           WHEN condition_3 THEN result
       END;
FROM table;
```

或

2. 
```sql
SELECT colum_1,
       CASE 
           WHEN condition_1 THEN result
           WHEN condition_2 THEN result
           WHEN condition_3 THEN result
       END; as '自訂欄為名稱'
FROM table;
```