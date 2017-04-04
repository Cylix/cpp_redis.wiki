<p align="center">
   <img src="https://raw.githubusercontent.com/Cylix/cpp_redis/master/assets/images/cpp_redis_logo.jpg"/>
</p>

# cpp_redis
## What's that?
cpp_redis is a C++11 Asynchronous Redis Client, with support for synchronous operations and pipelining.

Network is based on raw sockets API, making the library really lightweight.

The library is available on all platforms: Linux, Mac and Windows.

## Components
cpp_redis is composed of 4 major parts:
* A [Redis Client](https://github.com/Cylix/cpp_redis/wiki/Redis-Client), the client that provides communication with a Redis Server
* A [Redis Subscriber](https://github.com/Cylix/cpp_redis/wiki/Redis-Subscriber) intended to be used for PUB/SUB communication.
* A [Future Client](https://github.com/Cylix/cpp_redis/wiki/Future-Client), the client that provides communication with a Redis Server and returns `std::future` objects to handle replies.
* [Replies](https://github.com/Cylix/cpp_redis/wiki/Replies) that contains the replies returned by the Redis Server

## Wiki
The wiki contains documentation for the following elements:
* [Installation](https://github.com/Cylix/cpp_redis/wiki/Installation)
* [Compilation Customization](https://github.com/Cylix/cpp_redis/wiki/Compilation-and-installation-options)
* [Setting up your network module](https://github.com/Cylix/cpp_redis/wiki/Setting-up-your-network-module)
* [Redis Client](https://github.com/Cylix/cpp_redis/wiki/Redis-Client)
* [Redis Subscriber](https://github.com/Cylix/cpp_redis/wiki/Redis-Subscriber)
* [Future Client](https://github.com/Cylix/cpp_redis/wiki/Future-Client)
* [Replies](https://github.com/Cylix/cpp_redis/wiki/Replies)
* [Logger](https://github.com/Cylix/cpp_redis/wiki/Logger)
* [Examples](https://github.com/Cylix/cpp_redis/wiki/Examples)

Do not hesitate to reach out to me if you would like to get some documentation about something in particular.
