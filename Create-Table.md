## 建立表單

```sql
CREATE TABLE [IF NOT EXISTS] tableName( #[IF NOT EXISTS] 防止表單重複
    column_list_1 , # 多筆欄列以 ","分隔 
    column_name_2 data_type(length) [NOT NULL] [DEFAULT value] [AUTO_INCREMENT] column_constraint
    column_list_3 , #
)
```
1. column_name
2. NOT NULL : 不可為空
3. DEFAULT : 給定一初始值
4. AUTO_INCREMENT : 自動遞增
5. data_type : 資料型態與可選大小

## 設置主鍵與參考鍵

## 複製表單的[關聯綱要]()完全與被複製的表單一模一樣
```SQL
CREATE TABLE table_name_copy_ #表單名稱不可以有重複!!!!
LIKE table_name
```