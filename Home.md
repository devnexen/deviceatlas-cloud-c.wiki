# DeviceAtlas Cloud C / HOWTO

Once you have installed all the dependencies, you can just type cmake . && make which will build the library itself and the examples. The CMake process will eventually detect if libmemcached is installed.

## Examples

There are couple of configurations provided which use each a different cache provider. Eventually, you can set it to "mock" which means no caching but it'll always a request call to the Cloudservice, hence increasing your hits quota ...

- dacloud_batch [path to config file] [stdin, list of user agents], will print the detected properties plus the source (from the cloud service or from the cache), the number of available properties is dependant to your licence.
- dacloud_cppclient [path to config file] [user agent], will display the list of properties, just a "proof" of concept about using it inside C++ code.
- dacloud_mt [path to config file], will use the library in a Multithread context, 128.
- dacloud_simplebench [path to config file] [number of iterations (optional)], will proceed to a simple benchmarking the number of iterations by default is 1000.