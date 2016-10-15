# What's the IO Service?
The `cpp_redis IO Service` is the service that operates IO Handling.

It polls sockets for input and output, processes read and write operations and calls the appropriate callbacks.

The IO Service is defined as `cpp_redis::network::io_service`.

# Global Instance
For most use cases, you do not have to worry about the IO Service.

Therefore, a default global instance is provided and used by all your `redis_client` and `redis_subscriber`.

## Get the global instance
`cpp_redis::network::io_service` defines the following static function:
```cpp
static const std::shared_ptr<network::io_service>& get_global_instance(void);
```

Therefore, you can access the global io_service instance from anywhere by calling:
```cpp
cpp_redis::network::io_service::get_global_instance();
```

## Set the global instance
`cpp_redis::network::io_service` defines the following static function:
```cpp
static void set_global_instance(const std::shared_ptr<network::io_service>& instance);
```

Therefore, you can set the global io_service instance from anywhere by calling:
```cpp
cpp_redis::network::io_service::set_global_instance(some_instance);
```

# Custom instance
However, even though there is a default global instance, it does not mean that the io_service is a singleton.

You can create as many io_service as you want and assign specific io_service to your `redis_client` and `redis_subscriber` instances.

This can be useful in the case you want dedicated io_service for your clients or if you want different io_service configuration on different clients.

## Create a new io_service
`cpp_redis::network` defines the following function:
```cpp
std::shared_ptr<network::io_service> create_io_service(int max_nb_workers = DEFAULT_NB_IO_SERVICE_WORKERS);
```

Therefore, you can create a new io_service from anywhere by calling:
```cpp
# Default number of io_service workers
cpp_redis::network::create_io_service();
# Custom number of io_service workers
cpp_redis::network::create_io_service(16);
```

The optional parameter to `create_io_service` is the maximum number of workers for that io_service.

On windows, io_service is multithreaded: multiple workers are processing the IO operations and calling the several callbacks.

This parameter aims to configure the number of workers you wants for your custom io_service.

**This parameter is ignored on platforms different from Windows.**

## Set a custom io_service to your Redis clients
`redis_client` constructor is defined as follow:
```cpp
redis_client(const std::shared_ptr<network::io_service>& IO = nullptr);
```

`redis_subscriber` constructor is defined as follow:
```cpp
redis_subscriber(const std::shared_ptr<network::io_service>& IO = nullptr);
```

Therefore, you can easily create a new io_service and assign it to your Redis clients.

```cpp
# create a new io_service
auto io_service = cpp_redis::network::create_io_service();

# Uses custom io_service
cpp_redis::redis_client client(io_service);

# Uses default global io_service
cpp_redis::redis_client client;
```
