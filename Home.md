It's just quick overview all infrastructure.

We have:
- front-end
- gateway
- rabbit-mq
- redis
- compiler

We run all of that in containers
1. You need to create docker network
2. You need to edit redis.conf
 2.1 Comment `bind`
 2.2 Change `security mode` or something like this to `no`
 2.3 Uncomment and put the password to `requirepass`
3. You need to run redis container with our new network
4. You need to run gateway container with our new network and put args there `--spring.redis.host=redis --spring.redis.password=our_new_password`
