Postgres Code tips

# Code to print the variable and dynamic sql values
```sql
do
$$
declare myvariable varchar(30) := 'PrintThisValue';
BEGIN
raise notice '%', myvariable;
END;

$$

```
