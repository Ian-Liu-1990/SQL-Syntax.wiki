## [集合運算](https://www.mysqltutorial.org/sql-union-mysql.aspx)
### UNION
* **定義** : **聯集**運算，[***JOIN是作橫向結合 (合併多個資料表的各欄位)；而UNION則是作垂直結合(合併多個資料表中的紀錄)***，~不顯示重複~元素(項目)]()

```SQL
SELECT *
 FROM T1
UNION [DISTINCT(預設) | ALL]
SELECT *
 FROM T2
```
* **範例** : [列出所有**客戶與員工的名稱**，並**標示該名字**是來自客戶還是員工，最後依**照姓名排序**(網站範例)]()


### UNION ALL
* **定義** : [**聯集**運算，***顯示１次重複***元素(項目)]() 

```SQL
SELECT *
 FROM T1
UNION ALL
SELECT *
 FROM T2
```

### INTERSECT
* **定義** : **交集**運算，[查詢返回的資料集欄位名稱，***必需相同的資料型別及順序***，通常會依據第一個 SELECT 查詢的欄位名稱。，~不顯示重複~元素(項目)]()

```SQL
SELECT *
 FROM T1
INTERSECT
SELECT *
 FROM T2
```
* **其他２種模擬INTERSECT**

１. **INNER JOIN(要加DISTINCT刪除重複項)** : [**但兩張表有合併**，顯示兩者的共同欄位，還包括各自表內資訊]()
```SQL
SELECT DISTINCT *
FROM T1
INNER JOIN T2 ON T1.Column = T2.Column
```

２. **Where + IN子查詢** : [**但兩張表~沒有合併~**，只是顯示兩者的共同欄位]()
```SQL
SELECT DISTINCT *
FROM T1
WHERE T1.Column IN (
    SELECT T2.Column
    FROM T2
)
```

### MINUS
* **定義** :　[將(第一個查詢結果集) 減去- (***同時存在***於第一個查詢結果集與第二個查詢結果集的資料紀錄)，然後返回其結果。返回的資料集欄位名稱，通常會依據第一個 SELECT 查詢的欄位名稱。兩個 SELECT ***查詢的欄位需要是相同的資料型別及順序***。]()

* **範例** : [想查出有在台灣地區銷售但是沒有在中國大陸地區銷售的產品](https://www.fooish.com/sql/minus.html)

```SQL
SELECT *
 FROM T1
MINUS
SELECT *
 FROM T2
```
* **其他２種模擬MINUS**

１. **NOT IN + 子查詢INNER JOIN** : [所呈現的只有T1表，~**沒有多JOIN T2不重要的資訊進來**~]()
```SQL
SELECT *
FROM T1
WHERE T1.Column NOT IN (
    SELECT T1.Column
    FROM T1 
         INNER JOIN T2 ON T1.Column = T2.Column
)
```

２. **LEFT JOIN + IS NULL** : [與MINUS結果相同，網站證明](https://www.mysqltutorial.org/mysql-minus/)
```SQL
SELECT *
FROM T1
  LEFT JOIN T2 ON T1.Column = T2.Column
Where T1 IS NULL
```
