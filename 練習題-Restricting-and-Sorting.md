## 題目
1. `編寫查詢以顯示所有薪水不在$10,000到$15,000之間的僱員的名字（first_name，last_name）和薪水`，[**Hint:BETWEEN**]()，[**解題**]()

2. `編寫查詢以按升序顯示部門30或100中所有僱員的姓名（名字，姓氏）和部門ID`，[**HINT**: ２種作法表示]()，[**解題**]()

3. `編寫查詢以顯示所有薪水不在$ 10,000到$ 15,000之間並且在部門30或100中的所有僱員的姓名（first_name，last_name）和薪水。`[**HINT**: ２種作法表示]()，[**解題**]()

4. `編寫查詢以顯示1987年僱用的所有僱員的姓名（名字，姓氏）和僱用日期`[**HINT**:YEAR，DATE，MONTH](https://www.fooish.com/sql/date.html)[**解題**]()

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