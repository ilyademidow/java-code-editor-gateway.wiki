It's just quick overview all infrastructure.

We have:
- front-end
- gateway
- rabbit-mq
- redis
- compiler

We run all of that in containers
1. You need to create docker network
1. You need to edit redis.conf
1. Comment `bind`
1. Change `security mode` or something like this to `no`
1. Uncomment and put the password to `requirepass`
1. You need to run redis container with our new network
1. You need to run gateway container with our new network and put args there `--spring.redis.host=redis --spring.redis.password=our_new_password`
