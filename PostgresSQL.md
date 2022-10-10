# Welcome to the postgresSQL wiki!

 ## Select Duplicate:
 ### a) Without CTE:
```
select * from  customera where id not in(
select min(id) from customers 
group by name, address,age
order by name
);
```
### b) Without CTE using row_number():
```
select * from (
select *, row_number() 
	over(partition by user_name,email order by user_id asc) 
	row_no from users
	) x where row_no<>1;
```

### c) With CTE:
```
with cte (name,address) as (
	select name,address, row_number()  over(partition  by name,address order by id) row_n from customera
)
select * from cte where row_n>1;
```

## Remove duplicates:

### a) Without CTE:
```
delete from  customera where id not in(
select min(id) from customers 
group by name, address,age
order by name
);
```

### b) Without CTE using row_number():
```
delete from users where user_id in (
select user_id from (
select *, row_number() 
	over(partition by user_name,email order by user_id asc) 
	row_no from users
	) x where row_no<>1
	);
```

### c) WITH CTE:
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


### Que: Write a SQL query to display only the details of employees who either earn the highest salary or the lowest salary in each department from the employee table.

Ans: a) 
```
select * from(
select *, max(salary) over w max_sal, min(salary) over w min_sal from employee
window w as (partition by dept_name)
	) x where (x.salary=max_sal or x.salary=min_sal);
```

b) Using self join:
```
select * from employee e join(
select *, max(salary) over w max_sal, min(salary) over w min_sal from employee
window w as (partition by dept_name)
	) x on  x.emp_id=e.emp_id and (x.salary=max_sal or x.salary=min_sal) order by x.dept_name, x.salary;
```