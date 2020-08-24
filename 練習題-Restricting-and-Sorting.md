## 題目
1. `編寫查詢以顯示所有薪水不在$10,000到$15,000之間的僱員的名字（first_name，last_name）和薪水`，[**Hint:BETWEEN**]()，[**解題**]()

2. `編寫查詢以按升序顯示部門30或100中所有僱員的姓名（名字，姓氏）和部門ID`，[**HINT**: ２種作法表示]()，[**解題**]()

3. `編寫查詢以顯示所有薪水不在$ 10,000到$ 15,000之間並且在部門30或100中的所有僱員的姓名（first_name，last_name）和薪水，`[**HINT**: ２種作法表示]()，[**解題**]()

4. `編寫查詢以顯示1987年僱用的所有僱員的姓名（名字，姓氏）和僱用日期`，[**HINT**:YEAR，DATE，MONTH](https://www.fooish.com/sql/date.html)[**解題**]()

5. `編寫查詢以顯示所有名字中同時具有“ b”和“ c”的所有僱員的名字`[**HINT**:LIKE](https://www.fooish.com/sql/like.html)[**解題**]()

6. `查詢以顯示其工作是程序員(IT_PROG)，或貨運文員(SH_CLERK)且工資不等於$4,500，$10,000或$15,000的所有僱員的姓氏，工作和薪水。`[**HINT**:IN]()[**解題**]()

7. `編寫查詢以顯示姓名正好包含6個字符的員工的姓氏。`[**HINT**:_]()[**解題**]()

8. `編寫查詢以顯示以'e'作為第三個字符的員工的姓氏`。[**HINT**:_]()[**解題**]()

---------------------

## 練習
1.
```SQL
SELECT first_name, last_name, salary
FROM employees
WHERE salary NOT BETWEEN 10000 AND 15000;
```

2. 作法１
```SQL
SELECT first_name, last_name, salary
FROM employees AS E
WHERE E.DEPARTMENT_ID = 30 OR E.DEPARTMENT_ID = 100
ORDER BY E.EMPLOYEE_ID ASC
```
2. 作法２
```SQL
SELECT first_name, last_name, salary
FROM employees AS E
WHERE E.DEPARTMENT_ID IN(30, 100)
ORDER BY E.EMPLOYEE_ID ASC
```

3. 
```SQL
SELECT first_name, last_name, salary, department_id
FROM employees AS E
WHERE (E.SALARY NOT BETWEEN 10000 AND 15000) AND
      (E.DEPARTMENT_ID IN(30, 100))
```

4.
```SQL
SELECT first_name, last_name, hire_date 
FROM employees 
WHERE YEAR(hire_date)  LIKE '1987%';
```

5.
```SQL
SELECT E.FIRST_NAME
FROM employees AS E
WHERE E.FIRST_NAME LIKE "%b%" AND 
      E.FIRST_NAME LIKE "%c%"
```

6.
```SQL
SELECT last_name, job_id, ROUND(salary)
FROM employees
WHERE job_id IN ("IT_PROG", "SH_CLERK") AND
      salary NOT IN(4500, 10000, 15000);
```

7. 方法１
```SQL
SELECT last_name
FROM employees
WHERE LENGTH(Last_name) = 6
```

7. 方法２
```SQL
SELECT last_name
FROM employees
WHERE Last_Name LIKE "______"
```
 
8. 
```SQL
SELECT last_name
FROM employees
WHERE Last_Name LIKE "__e"
```