## 題目
1. `編寫查詢以獲取所有員工名字的前三個字符。 Table employees`，[Hint: **SUBSTRING()**]()，[**解答**]()

2. `編寫查詢以大寫形式從employees表中的FIRST_NAME獲取所有名字。 Table employees`，[Hint: **UPPER()**]()，[**解答**]()

3. `編寫查詢以從employees表中獲取所有僱員的姓名（格式如下，Ellen Abel，Sundar Ande等）`，[Hint: **CONCAT()**]()，[**解答**]()

4. `編寫查詢以從僱員表中獲取名字後，從兩側刪除空格`，[Hint: **TRIM()**](https://www.fooish.com/sql/trim-function.html)，[**解答**]()

5. `編寫查詢以從employees表中獲取僱員姓名（first_name，last_name）的長度`，[Hint: **LENGTH()**](https://www.fooish.com/sql/length-function.html)，[**解答**]()

6. `編寫查詢以檢查employee表的first_name字段是否包含數字。`，[Hint: **Regex()**](https://www.fooish.com/regex-regular-expression/)，[**解答**]()

7. `編寫查詢以從表中選擇前10條記錄。`，[Hint: **LIMIT()**](https://www.fooish.com/sql/top-limit-rownum.html)，[**解答**]()

8. `編寫查詢以獲取每位員工的月薪（小數點後兩位）進入編輯器注意：假設薪金字段提供“年薪”信息。`[Hint: **ROUND()**](https://www.fooish.com/sql/round-function.html)，[**解答**]()
---------------------------
## 解答

### 1. 
```SQL
SELECT SUBSTRING(first_name,1,3) 
     FROM employees;
```

### 2. 
```SQL
SELECT UPPER(FIRST_NAME) 
     FROM employees;
```

### 3.
```SQL
SELECT  CONCAT(first_name,' ', last_name) 'Employee Name' 
FROM employees;
```

### 4.
```SQL
SELECT TRIM(first_name) 
    FROM employees;
```

### 5.
```SQL
SELECT FIRST_NAME, LAST_NAME, LENGTH(FIRST_NAME)+LENGTH(LAST_NAME) AS length
FROM employees
``` 

### 6.
```SQL
SELECT * 
   FROM employees 
   WHERE  first_name REGEXP  '[0-9]';
```

### 7.
```SQL
SELECT *
FROM employees
LIMIT 10  
```
### 8.
```SQL
SELECT ROUND(salary/12, 2) AS "monthly_salary" 
FROM employees
```