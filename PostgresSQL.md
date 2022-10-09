# Welcome to the postgresSQL wiki!

## # select duplicate:

`**select name,age,addresss,count(1) from customera **`
`**group by name,age,address having count(1)>1;**`

## Remove duplicates:

a) Method1:

`delete from customera`
`where id in`
`(`
`select max(id) from customera `
`group by name,age,address having count(1)>1`
`) ;`