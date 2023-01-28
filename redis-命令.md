```
Main:conf.AddService(redisService())
    |
    V
    redisService:redisServiceHandler
        |
        V
        redisServiceHandler:redisServiceExecArgs(s, client, conn, args)
            |
            V
            // send
            redisServiceExecArgs:s.Send(args, &client.opts)
            // resp
            redisServiceExecArgs:redisConnWriteAny
```