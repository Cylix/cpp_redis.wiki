`cpp_redis::future_client` is a [redis_client](https://github.com/Cylix/cpp_redis/wiki/Redis-Client).

The main difference is that the commands do not require a callback as a parameter. Instead, they return `std::future` objects that can be used by the caller.

`cpp_redis::future_client` works exactly the same way as the `cpp_redis::redis_client` but just provides another way to manage replies.

It is meant to be used for sending commands to the remote server and receiving its replies.

The client supports `asynchronous` requests, as well as `synchronous` ones. Moreover, `commands pipelining` is supported.

# Methods

## connect
```cpp
void connect(const std::string& host = "127.0.0.1", unsigned int port = 6379, const disconnection_handler& handler = nullptr)
```

**Description**

Connects to the Redis Server. Connection is done synchronously.
Throws redis_error in case of failure or if client if already connected.

Also sets the disconnection handler which is called whenever a disconnection has occurred.
Disconnection handler is an `std::function<void(redis_client&)>`.

**Parameters**

|Type|Name|Description|
|----|----|-----------|
|const std::string&|host|Host to be connected to|
|unsigned int|port|Port of the hot to be connected to. If port is 0, host will be considered as a path to a unix socket and port will be ignored.|
|const disconnection_handler&|handler|Callback to be called on client disconnection|

**Return Value**

None.




## disconnect
```cpp
void disconnect(bool wait_for_removal = false)
```

**Description**

Disconnects client from remote host.
Throws redis_error if the client is not connected to any server.

**Parameters**

|Type|Name|Description|
|----|----|-----------|
|bool|wait_for_removal|When sets to true, `disconnect` blocks until the underlying TCP client has been effectively removed from the `io_service` and that all the underlying callbacks have completed.|

**Return Value**

None.




## is_connected
```cpp
bool is_connected(void)
```

**Description**

Returns whether the client is connected or not.

**Parameters**

None.

**Return Value**

Whether the client is connected or not.





## send
```cpp
future send(const std::vector<std::string>& redis_cmd)
```

**Description**

Sends a command and returns a future to handle the reply.

The command is not effectively sent immediately but stored in an internal buffer until `commit()` is called.

**Parameters**

|Type|Name|Description|
|----|----|-----------|
|const std::vector<std::string>&|redis_cmd|Vector of std::string containing the command to be executed. Each item in the vector is supposed to be one word of the command like `{ "GET", "hello" }`|

**Return Value**

std::future<cpp_redis::reply> that can be used to access the reply.




## commit
```cpp
future_client& commit(void)
```

**Description**

Sends all the commands that have been stored by calling `send()` since the last `commit()` call to the redis server.

That is, pipelining is supported in a very simple and efficient way: `client.send(...).send(...).send(...).commit()` will send the 3 commands at once (instead of sending 3 network requests, one for each command, as it would have been done without pipelining).

Pipelined commands are `always` removed from the buffer, even in the case of an error (for example, calling `commit` while the client is not connected, something that throws an exception).

`commit()` works asynchronously: it returns immediately after sending the queued requests and replies are processed asynchronously.

Another version of `commit()`, `sync_commit()`, provides a synchronous version of the commit function. It sends all the requests and waits that all replies are received.

`sync_commit()` also support timeout, using `std::chrono`: `client.sync_commit(std::chrono::milliseconds(100));`.

**Parameters**

None.

**Return value**

Reference to the current instance of the future_client object.




## Commands
The following list contains all the supported commands. If a command is missing or that the method to call that command is not convenient, please consider using the `send()` method directly.

All the following member functions are wrappers for the `send()` function to provide more code clarity.

```cpp
future append(const std::string& key, const std::string& value);
future auth(const std::string& password);
future bgrewriteaof();
future bgsave();
future bitcount(const std::string& key);
future bitcount(const std::string& key, int start, int end);
future bitop(const std::string& operation, const std::string& destkey, const std::vector<std::string>& keys);
future bitpos(const std::string& key, int bit);
future bitpos(const std::string& key, int bit, int start);
future bitpos(const std::string& key, int bit, int start, int end);
future blpop(const std::vector<std::string>& keys, int timeout);
future brpop(const std::vector<std::string>& keys, int timeout);
future brpoplpush(const std::string& src, const std::string& dst, int timeout);
future client_list();
future client_getname();
future client_pause(int timeout);
future client_reply(const std::string& mode);
future client_setname(const std::string& name);
future cluster_addslots(const std::vector<std::string>& p_slots);
future cluster_count_failure_reports(const std::string& node_id);
future cluster_countkeysinslot(const std::string& slot);
future cluster_delslots(const std::vector<std::string>& p_slots);
future cluster_failover();
future cluster_failover(const std::string& mode);
future cluster_forget(const std::string& node_id);
future cluster_getkeysinslot(const std::string& slot, int count);
future cluster_info();
future cluster_keyslot(const std::string& key);
future cluster_meet(const std::string& ip, int port);
future cluster_nodes();
future cluster_replicate(const std::string& node_id);
future cluster_reset(const std::string& mode = "soft");
future cluster_saveconfig();
future cluster_set_config_epoch(const std::string& epoch);
future cluster_setslot(const std::string& slot, const std::string& mode);
future cluster_setslot(const std::string& slot, const std::string& mode, const std::string& node_id);
future cluster_slaves(const std::string& node_id);
future cluster_slots();
future command();
future command_count();
future command_getkeys();
future command_info(const std::vector<std::string>& command_name);
future config_get(const std::string& param);
future config_rewrite();
future config_set(const std::string& param, const std::string& val);
future config_resetstat();
future dbsize();
future debug_object(const std::string& key);
future debug_segfault();
future decr(const std::string& key);
future decrby(const std::string& key, int val);
future del(const std::vector<std::string>& key);
future discard();
future dump(const std::string& key);
future echo(const std::string& msg);
future eval(const std::string& script, int numkeys, const std::vector<std::string>& keys, const std::vector<std::string>& args);
future evalsha(const std::string& sha1, int numkeys, const std::vector<std::string>& keys, const std::vector<std::string>& args);
future exec();
future exists(const std::vector<std::string>& keys);
future expire(const std::string& key, int seconds);
future expireat(const std::string& key, int timestamp);
future flushall();
future flushdb();
future geoadd(const std::string& key, const std::vector<std::tuple<std::string, std::string, std::string>>& long_lat_memb);
future geohash(const std::string& key, const std::vector<std::string>& members);
future geopos(const std::string& key, const std::vector<std::string>& members);
future geodist(const std::string& key, const std::string& member_1, const std::string& member_2, const std::string& unit = "m");
future get(const std::string& key);
future getbit(const std::string& key, int offset);
future getrange(const std::string& key, int start, int end);
future getset(const std::string& key, const std::string& val);
future hdel(const std::string& key, const std::vector<std::string>& fields);
future hexists(const std::string& key, const std::string& field);
future hget(const std::string& key, const std::string& field);
future hgetall(const std::string& key);
future hincrby(const std::string& key, const std::string& field, int incr);
future hincrbyfloat(const std::string& key, const std::string& field, float incr);
future hkeys(const std::string& key);
future hlen(const std::string& key);
future hmget(const std::string& key, const std::vector<std::string>& fields);
future hmset(const std::string& key, const std::vector<std::pair<std::string, std::string>>& field_val);
future hset(const std::string& key, const std::string& field, const std::string& value);
future hsetnx(const std::string& key, const std::string& field, const std::string& value);
future hstrlen(const std::string& key, const std::string& field);
future hvals(const std::string& key);
future incr(const std::string& key);
future incrby(const std::string& key, int incr);
future incrbyfloat(const std::string& key, float incr);
future info(const std::string& section = "default");
future keys(const std::string& pattern);
future lastsave();
future lindex(const std::string& key, int index);
future linsert(const std::string& key, const std::string& before_after, const std::string& pivot, const std::string& value);
future llen(const std::string& key);
future lpop(const std::string& key);
future lpush(const std::string& key, const std::vector<std::string>& values);
future lpushx(const std::string& key, const std::string& value);
future lrange(const std::string& key, int start, int stop);
future lrem(const std::string& key, int count, const std::string& value);
future lset(const std::string& key, int index, const std::string& value);
future ltrim(const std::string& key, int start, int stop);
future mget(const std::vector<std::string>& keys);
future migrate(const std::string& host, int port, const std::string& key, const std::string& dest_db, int timeout, bool copy = false, bool replace = false, const std::vector<std::string>& keys = {});
future monitor();
future move(const std::string& key, const std::string& db);
future mset(const std::vector<std::pair<std::string, std::string>>& key_vals);
future msetnx(const std::vector<std::pair<std::string, std::string>>& key_vals);
future multi();
future object(const std::string& subcommand, const std::vector<std::string>& args);
future persist(const std::string& key);
future pexpire(const std::string& key, int milliseconds);
future pexpireat(const std::string& key, int milliseconds_timestamp);
future pfadd(const std::string& key, const std::vector<std::string>& elements);
future pfcount(const std::vector<std::string>& keys);
future pfmerge(const std::string& destkey, const std::vector<std::string>& sourcekeys);
future ping();
future ping(const std::string& message);
future psetex(const std::string& key, int milliseconds, const std::string& val);
future publish(const std::string& channel, const std::string& message);
future pubsub(const std::string& subcommand, const std::vector<std::string>& args);
future pttl(const std::string& key);
future quit();
future randomkey();
future readonly();
future readwrite();
future rename(const std::string& key, const std::string& newkey);
future renamenx(const std::string& key, const std::string& newkey);
future restore(const std::string& key, int ttl, const std::string& serialized_value);
future restore(const std::string& key, int ttl, const std::string& serialized_value, const std::string& replace);
future role();
future rpop(const std::string& key);
future rpoplpush(const std::string& src, const std::string& dst);
future rpush(const std::string& key, const std::vector<std::string>& values);
future rpushx(const std::string& key, const std::string& value);
future sadd(const std::string& key, const std::vector<std::string>& members);
future save();
future scard(const std::string& key);
future script_debug(const std::string& mode);
future script_exists(const std::vector<std::string>& scripts);
future script_flush();
future script_kill();
future script_load(const std::string& script);
future sdiff(const std::vector<std::string>& keys);
future sdiffstore(const std::string& dst, const std::vector<std::string>& keys);
future select(int index);
future set(const std::string& key, const std::string& value);
future set_advanced(const std::string& key, const std::string& value, bool ex = false, int ex_sec = 0, bool px = false, int px_milli = 0, bool nx = false, bool xx = false);
future setbit_(const std::string& key, int offset, const std::string& value);
future setex(const std::string& key, int seconds, const std::string& value);
future setnx(const std::string& key, const std::string& value);
future setrange(const std::string& key, int offset, const std::string& value);
future shutdown();
future shutdown(const std::string& save);
future sinter(const std::vector<std::string>& keys);
future sinterstore(const std::string& dst, const std::vector<std::string>& keys);
future sismember(const std::string& key, const std::string& member);
future slaveof(const std::string& host, int port);
future slowlog(const std::string& subcommand);
future slowlog(const std::string& subcommand, const std::string& argument);
future smembers(const std::string& key);
future smove(const std::string& src, const std::string& dst, const std::string& member);
future spop(const std::string& key);
future spop(const std::string& key, int count);
future srandmember(const std::string& key);
future srandmember(const std::string& key, int count);
future srem(const std::string& key, const std::vector<std::string>& members);
future strlen(const std::string& key);
future sunion(const std::vector<std::string>& keys);
future sunionstore(const std::string& dst, const std::vector<std::string>& keys);
future sync();
future time();
future ttl(const std::string& key);
future type(const std::string& key);
future unwatch();
future wait(int numslaves, int timeout);
future watch(const std::vector<std::string>& keys);
future zcard(const std::string& key);
future zcount(const std::string& key, int min, int max);
future zcount(const std::string& key, double min, double max);
future zcount(const std::string& key, const std::string& min, const std::string& max);
future zincrby(const std::string& key, int incr, const std::string& member);
future zincrby(const std::string& key, double incr, const std::string& member);
future zincrby(const std::string& key, const std::string& incr, const std::string& member);
future zlexcount(const std::string& key, int min, int max);
future zlexcount(const std::string& key, double min, double max);
future zlexcount(const std::string& key, const std::string& min, const std::string& max);
future zrange(const std::string& key, int start, int stop, bool withscores = false);
future zrange(const std::string& key, double start, double stop, bool withscores = false);
future zrange(const std::string& key, const std::string& start, const std::string& stop, bool withscores = false);
future zrank(const std::string& key, const std::string& member);
future zrem(const std::string& key, const std::vector<std::string>& members);
future zremrangebylex(const std::string& key, int min, int max);
future zremrangebylex(const std::string& key, double min, double max);
future zremrangebylex(const std::string& key, const std::string& min, const std::string& max);
future zremrangebyrank(const std::string& key, int start, int stop);
future zremrangebyrank(const std::string& key, double start, double stop);
future zremrangebyrank(const std::string& key, const std::string& start, const std::string& stop);
future zremrangebyscore(const std::string& key, int min, int max);
future zremrangebyscore(const std::string& key, double min, double max);
future zremrangebyscore(const std::string& key, const std::string& min, const std::string& max);
future zrevrange(const std::string& key, int start, int stop, bool withscores = false);
future zrevrange(const std::string& key, double start, double stop, bool withscores = false);
future zrevrange(const std::string& key, const std::string& start, const std::string& stop, bool withscores = false);
future zrevrank(const std::string& key, const std::string& member);
std::futur zscore(const std::string& key, const std::string& member);
```
