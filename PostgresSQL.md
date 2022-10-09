# Welcome to the postgresSQL wiki!

## # select duplicate:
 ### a) Without CTE:
```
**select name,age,addresss,count(1) from customera **
**group by name,age,address having count(1)>1;**
```

b) With CTE:
`with cte (name,address) as (`
	`select name,address, row_number()  over(partition  by name,address order by id) row_n from customera`
`)`
`select * from cte where row_n>1;`


## Remove duplicates:

a) Method1:

`delete from customera`
`where id in`
`(`
`select max(id) from customera `
`group by name,age,address having count(1)>1`
`) ;`