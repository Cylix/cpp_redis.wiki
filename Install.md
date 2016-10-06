# Install

## Requirements
* C++11
* Mac or Linux environment (no support for Windows platforms)

## Compiling and installing
The library is based on `cmake` for the compilation. In order to build the library, follow these steps:

```bash
# Clone the project
git clone https://github.com/Cylix/cpp_redis.git
# Go inside the the project directory
cd cpp_redis
# Create a build directory and move into it
mkdir build && cd build
# Generate the Makefile using CMake
cmake ..
# Build the library
make
# Install the library
make install
```

Then, you just have to include `<cpp_redis/cpp_redis>` in your source files and link the `cpp_redis` library with your project.

## Compilation and installation options
### Custom installation directory
By default, the `make install` command will install the library globally in your system (`/usr/lib` for example).

You can change that location by using a dedicated cmake option:
```bash
cmake -DCMAKE_INSTALL_PREFIX=/destination/path ..
```

### Custom socket read size
```bash
 # Change the read size used to read data from sockets (default value: 4096)
cmake .. -DCPP_REDIS_READ_SIZE=4096
```

### Building tests
```bash
cmake .. -DBUILD_EXAMPLES=true
```
You will also need to install some dependencies required to build the tests (GoogleTest).

This can be done by executing the `install_deps.sh` script, located in the root of the repository. This script installs the dependencies locally: no dependency is installed globally in your system.

### Building examples
```bash
cmake .. -DBUILD_EXAMPLES=true
```
