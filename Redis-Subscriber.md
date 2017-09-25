The `cpp_redis::subscriber` is meant to be used for PUB/SUB communication with the Redis server.

Please do not use `cpp_redis::client` to subscribe to some Redis channels as:
* the behavior is undefined
* `cpp_redis::client` is not meant for that

[Full documentation on Doxygen](https://cylix.github.io/cpp_redis/html/classcpp__redis_1_1subscriber.html)
