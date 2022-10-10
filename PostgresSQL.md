# Welcome to the postgresSQL wiki!

 ## Select Duplicate:
 ### a) Without CTE:
```
select * from  users where customera not in(
select min(id) from customers 
group by name, address,age
order by name
);
```

### b) With CTE:
```
with cte (name,address) as (
	select name,address, row_number()  over(partition  by name,address order by id) row_n from customera
)
select * from cte where row_n>1;
```

## Remove duplicates:

### a) Without CTE:
```
delete from customera
where id in
(
select max(id) from customera
group by name,age,address having count(1)>1
) ;
```

### b) WITH CTE:
```
with CTE(id,name,address,row_n) as (
	select id,name,address, row_number()  
	over(partition  by name,address order by id) 
	as row_n from customera
)
delete from customera where id in
(select id from cte where row_n>1
 );
```