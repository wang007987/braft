# AGENTS.md

## Cursor Cloud specific instructions

### Overview

braft is an industrial-grade C++ implementation of the RAFT consensus algorithm built on top of [brpc](https://github.com/apache/brpc). It produces a static/shared library (`libbraft`) plus a CLI tool, and includes three example applications (counter, atomic, block).

### Compiler and dependency versions

- **Compiler:** Use `gcc-11` / `g++-11`. The system default Clang 18 and GCC 13 cause build failures due to C++11 strict mode incompatibilities with system headers.
- **Protobuf:** Built from source — v3.19.6 with `-DCMAKE_POSITION_INDEPENDENT_CODE=ON`. System protobuf (3.21+) has namespace conflicts with brpc/braft.
- **brpc:** Built from source — v1.3.0 (`apache/brpc` tag `1.3.0`). The WORKSPACE file pins brpc 1.1.0 for Bazel but that version fails with Ubuntu 24.04 headers; 1.3.0 is the earliest compatible release.
- **gtest:** Built from source — v1.12.1. System gtest 1.14 requires C++14 which is incompatible with braft's C++11 mode.
- All built dependencies are installed to `/usr/local`.

### Build commands

```bash
# Build braft library (without tests):
cd /workspace && rm -rf bld && mkdir bld && cd bld
cmake .. -DCMAKE_C_COMPILER=gcc-11 -DCMAKE_CXX_COMPILER=g++-11
make -j$(nproc)

# Build with unit tests:
cmake .. -DCMAKE_C_COMPILER=gcc-11 -DCMAKE_CXX_COMPILER=g++-11 -DBUILD_UNIT_TESTS=ON
make -j$(nproc)
```

### Running tests

```bash
cd /workspace/bld/test
sh ../../test/run_tests.sh
```

Individual tests can be run directly, e.g. `./test_ballot`. Note: `test_cli`'s `CliTest.change_peer` may fail intermittently due to timing sensitivity in the distributed consensus logic — this is a known flaky test in CI-like environments.

### Running the counter example (hello world)

```bash
# Build the counter example:
cd /workspace/example/counter && mkdir -p bld && cd bld
cmake .. -DCMAKE_C_COMPILER=gcc-11 -DCMAKE_CXX_COMPILER=g++-11 -DCMAKE_PREFIX_PATH=/workspace/bld/output
make -j$(nproc)

# Copy binaries and run:
cp counter_server counter_client ..
cd /workspace/example/counter
bash run_server.sh --server_num=3 --clean   # starts 3 RAFT nodes on ports 8100-8102
bash run_client.sh --log_each_request=true   # sends fetch_add requests
bash stop.sh                                 # stops the cluster
```

### Key caveats

- The thirdparty dependencies (protobuf, brpc, gtest) are pre-built and installed at `/usr/local`. If you need to rebuild, sources are in `/workspace/thirdparty/`.
- Always pass `-DCMAKE_C_COMPILER=gcc-11 -DCMAKE_CXX_COMPILER=g++-11` to cmake invocations.
- Run `sudo ldconfig` if you encounter shared library loading errors after rebuilding dependencies.
- The build directory is `/workspace/bld`; built artifacts go to `/workspace/bld/output/`.
