Welcome to the alpine-mongo wiki!

### 关于 alpine mongodb supervisor Docker 注意事项

1. alpine在更新数据源时，使用 `apk update` 比 `apk add --no-cache` 成功率更高一些
2. 如果要部署MongoDB的容器，那么MongoDB要以非root用户（默认mongodb用户）来启动mongod服务。
3. 如果在容器中单独部署mongodb服务，可以使用gosu来调用：`gosu mongodb mongod --config /etc/config/mongodb.conf`
4. 如果在容器中使用supervisor启动mongodb服务，supervisor的配置项中要以mongodb用户来启动：

```
[program:mongod]
command=/usr/bin/mongod --config /app/conf/mongod.conf
autostart=true
autorestart=true
user=mongodb
startsecs=10
startretries=3
stdout_logfile=/app/logs/mongo_out.log
stderr_logfile=/app/logs/mongo_err.log
```

5. 在mongodb容器中，要注意为mongodb所在数据库存放位置给与必要的权限：`chown -R mongodb:mongodb /app/*`
