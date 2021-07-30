# Redis Cheatsheet

## docker cli
`docker-compose exec redis redis-cli`

## Connecting using redis-cli via bash
Run redis-cli, located in the /opt/redislabs/bin directory, to connect to port 12000 and store and retrieve a key in database1
```
# sudo /opt/redislabs/bin/redis-cli -p 12000
127.0.0.1:16653> set key1 123
OK
127.0.0.1:16653> get key1
"123"
```

## Auth
`auth admin password`  
or  
`auth password`

## Cli commands
Find keys with param
`KEYS *`
Example
```
1) "Employee:2"
2) "Employee"
3) "Employee:1"
```

Gets all the fields and values stored in a hash at the specified key
`HGETALL employee:1`
Example
```
 1) "_class"
 2) "uk.co._4loop.redis.model.Employee"
 3) "department"
 4) "dev"
 5) "email"
 6) "email@phil-milne.co.uk"
 7) "id"
 8) "2"
 9) "name"
10) "phil"
```