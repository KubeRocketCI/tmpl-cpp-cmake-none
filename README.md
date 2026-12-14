# tmpl-cpp-cmake-none

KubeRocketCI template for a small HTTP server written in C++, built with cmake.

It starts a [GNU libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/) server on port 8080 and includes unit tests.

## Stack

| Component | Version |
|---|---|
| Language | C++17 (GCC) |
| Build tool | cmake |
| HTTP library | libmicrohttpd, prebuilt for Linux x86_64 in `lib/` |
| Unit tests | a small test runner in `tests/test_main.cpp` |
| Runtime image | `ubuntu:24.04` |

## Build and test

You need `build-essential` and `cmake` on Linux x86_64.

```bash
mkdir -p build && cd build
cmake ..          # generates the build files; binaries go to target/
make              # builds target/app and target/test_main
LD_LIBRARY_PATH=../lib ../target/test_main
```

## Run

```bash
LD_LIBRARY_PATH=lib ./target/app
```

## Docker

The Dockerfile copies the compiled `target/app` and the bundled library, so build first:

```bash
docker build -t tmpl-cpp-cmake-none .
docker run --rm -p 8080:8080 tmpl-cpp-cmake-none
```

## Notes

- The libmicrohttpd binaries are committed to the repository, so this template builds on Linux x86_64 only.

## License

Apache License 2.0, see [LICENSE](LICENSE). libmicrohttpd and Unity keep their own licenses.
