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

