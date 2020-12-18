# CTE 語法
1. [**功能**]() : **被命名為一個暫時結果集合**，集合來源只存在自一單一SQL敘述的作用域中 e.g:SELECT，INSERT，UPDATE，DELETE
2. 包含: [**關鍵字WITH**]()
    1. the **cte_name**,
    2. an **optional column list**, 查詢的欄位數量必須和column_list一致，若沒有設定column_list則與查詢欄位一致
    3. and a query that defines the CTE
3. 語法:
```sql
WITH CTE_NAME (column_list)
AS(
    query
)
``` 
4. 特色:有別於衍生表格，CTE可自己參考自己且呼叫多次

# 管線的概念
1. 第一個WITH的表單結果可成為 下一個WITH的表單操作
```sql
WITH tableName_1 AS(
    DML
), WITH tableName_2 AS(
    DML
) SELECT *
  from tableName_2
```

# 遞迴CTE
* **定義** : 子查詢的對象需要參考自己
```sql
WITH RECURSIVE tableName AS(
    initial_query
UNION ALL
    recursive_query
)
```
