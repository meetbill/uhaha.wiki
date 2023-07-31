# kvdb
# Redis 基本数据结构
Redis 有 6 种基础数据结构，它们分别是：string(字符串)、list(列表)、hash(字典)、set(集合) 、 zset(有序集合)和 Stream(流)

## NoSQL Command support

| Strings  | Hashes |Lists | Sets |Sorted Sets |
| ------------- | ------------- | ------------- |------------- |------------- |
| APPEND  | HSET|RPUSH | SADD| ZADD|
| BITCOUNT | HGET |LPOP  | SCARD| ZCARD|
| BITOP | HDEL |LINDEX  | SDIFF| ZCOUNT|
| BITPOS | HEXISTS |LPUSH  | SDIFFSTORE| ZREM|
| DECR| HGETALL |RPOP | SINTER| ZCLEAR|
| DECRBY | HINCRBY |LRANGE  | SINTERSTORE| ZRANK|
| DEL | HKEYS |LSET  | SISMEMBER| ZRANGE|
| EXISTS  | HLEN  |LLEN  | SMEMBERS| ZREVRANGE|
| GET | HMGET|RPOPLPUSH  | SREM| ZSCORE|
| GETBIT | HMSET |LCLEAR  | SUNION|ZINCRBY |
| SETBIT | HSETEX  |LCLEAR  | SUNIONSTORE| ZREVRANK|
| GETRANGE| HSTRLEN  |LMCLEAR  | SCLEAR|ZRANGEBYSCORE |
| GETSET | HVALS  |LEXPIRE  |SMCLEAR | ZREVRANGEBYSCORE|
| INCR | HCLEAR  |LEXPIREAT  |SEXPIRE | ZREMRANGEBYSCORE|
| EXISTS  | HMCLEAR  |LKEYEXISTS  | SEXPIRE| ZREMRANGEBYRANK|
| GET | HEXPIRE |LTRIM  |SEXPIREAT | |
| GETBIT | HEXPIREAT |LTTL  |STTL | |
| SETBIT | HKEYEXIST |  |SPERSIST | |
| GETRANGE| HTTL  |   |SKEYEXISTS | |
| GETSET |   |  | | |
| INCRBY |   |  | | |
| GET |  |  | | |
| MGET |  |  | | |
| MSET |   |  | | |
| SET|   |  | | |
| SETEX |   |  | | |
| SETEXAT |   |  | | |
| SETRANGE |   |  | | |
| EXPIRE|   |  | | |
| EXPIREAT |   |  | | |
| TTL |   |  | | |
# 百川依赖的命令
```
"DEL"
"EVAL"
"EXISTS"
"EXPIRE"
"HGETALL"
"HINCRBY"
"HINCRBYFLOAT"
"HMGET"
"HMSET"
"HSET"
"LLEN"
"lpop"
"LPUSH"
"PEXPIRE"
"RPUSH"
"SADD"
"SMEMBERS"
"SREM"
"zadd"
"ZADD"
"ZCARD"
"ZRANGEBYSCORE"
"ZREM"
"ZREMRANGEBYSCORE"
```
# 传送门
> * https://github.com/IceFireDB/IceFireDB
>   * strings: https://github.com/IceFireDB/IceFireDB/blob/main/strings.go
>   * lists: https://github.com/IceFireDB/IceFireDB/blob/main/lists.go
>   * set: https://github.com/IceFireDB/IceFireDB/blob/main/set.go
>   * hashes: https://github.com/IceFireDB/IceFireDB/blob/main/hashes.go
>   * zset: https://github.com/IceFireDB/IceFireDB/blob/main/sorted_sets.go
> * https://github.com/HDT3213/godis
> * https://github.com/reborndb/qdb
> * https://github.com/deepfabric/elasticell