# Library `grpc` for the `jst` build system

Target definitions for building `grpc` from source. By default, this
library is built with the system toolchain and system dependencies
`ssl`, `re2`, `absl`, `zlib`, and `cares`. To use different ones
see [Repository Remapping](#repository-remapping) below.

> [!NOTE]
> gRPC always bundles Protobuf as it needs to link some of its internals
> (`libprotoc`) for plugin support.

To obtain a local installation, run:
```sh
jst install -o .local               # only grpc plugins
jst install -o .local @protobuf//:  # also proto compiler
```

For a local installation with all dependencies bundled, run:
```sh
jst install -C bundled.json -o .local               # only grpc plugins
jst install -C bundled.json -o .local @protobuf//:  # also proto compiler
```

## How to import this Repository

To import `grpc` to your repository, add the following code to the
*imports section* of your `repos.in.json` and run `jst lock` to generate the
final repository lock-file

```jsonc
"imports": [
  {
    "source": "git",
    "branch": "grpc/v1.83.0",
    "url": "https://github.com/jst-build/imports-cc",
    "repos": [{"alias": "grpc"}]
  },
  // ...
],
```

## Provided Targets

The provided targets are either producing an installation directory
(`{bin,lib,include}`) or a build dependency target, to be consumed via the
`deps` field of `//cc:binary` and `//cc:library` rules.

Available targets are:

- `ALL`/`INSTALL`: Installs gRPC and its protoc plugin into an
  installation-style tree.
- `grpc`: The gRPC core library (secure build, C API).
- `gpr`: gRPC's portability layer (platform/OS abstraction utilities).
- `grpcxx`: The gRPC C++ API (`libgrpc++`), built on top of the gRPC core
  library.
- `grpc_unsecure`: The gRPC core library without TLS/security support (C API).
- `grpcxx_unsecure`: The gRPC C++ API without TLS/security support
  (`libgrpc++_unsecure`), built on top of `grpc_unsecure`.
- One target per language-specific `protoc` plugin (C++, C#, Node.js, Obj-C,
  PHP, Ruby) for generating gRPC service stubs from `.proto` files.
  (e.g. `grpc_cpp_plugin`, `grpc_csharp_plugin`, `grpc_node_plugin`,
  `grpc_objective_c_plugin`, `grpc_php_plugin`, `grpc_ruby_plugin`)

## General Configuration

|Variable|Description|
|-|-|
| `OS` | Operating system to build for. |
| `ARCH` | The underlying architecture. Used as a default for `TARGET_ARCH` if that is not set. |
| `HOST_ARCH` | The architecture on which the build actions are carried out. |
| `TARGET_ARCH` | The architecture for which to build the binary. |
| `TOOLCHAIN_CONFIG` | The toolchain configuration. Use field `FAMILY` to specify the compiler family. |
| `DEBUG` | Either `true` to build the debug version, or a map enabling and configuring the debug version. |
| `CC` | The C compiler to use. |
| `CFLAGS` | The C compiler flags to use. |
| `ADD_CFLAGS` | Additional C compiler flags. |
| `CXX` | The C++ compiler to use. |
| `CXXFLAGS` | The C++ compiler flags to use. |
| `ADD_CXXFLAGS` | Additional C++ compiler flags. |
| `ADD_LDFLAGS` | Additional linker flags. |
| `BUILD_POSITION_INDEPENDENT` | Build as position independent code. |
| `AR` | The archiver to use. |
| `ENV` | Map from strings to strings. The build environment to be used for build actions. Typically used to include an unusual value of `PATH`. |
| `LOCALBASE` | Use this localbase for building against system libs (e.g., `"/usr"`). |
| `PKG_CONFIG_ARGS` | Additional `pkg-config` arguments (e.g. `"--define-prefix"` or `"--static"`) |
| `BUILD_SHARED` | Boolean. Build all libraries as shared libraries. Default `false`. |

> This list is generated — run `jst describe` for the always-current,
> authoritative version.

> **Example:** Build all libraries as shared libraries:
> ```sh
> jst install -o .local -DBUILD_SHARED
> ```

## Repository Remapping

This repository can be imported with its toolchain and Protobuf remapped and
its system dependencies rebound:

- `toolchain` (remap): The base toolchain used to build gRPC and Protobuf.
  (default: [system toolchain](https://github.com/jst-build/toolchains-cc/blob/system/README.md))
- `protobuf` (remap): The bundled Protobuf dependency, providing `protoc`,
  `libprotobuf`, and `libprotoc`.
- `ssl`, `absl`, `zlib`, `re2`, `cares` (rebind): The SSL, Abseil, zlib, RE2,
  and c-ares dependencies. (default: system libraries, via pkg-config)

The system dependencies are bindings of the `grpc` repository itself, all
bound to the local `system_deps` repository by default (which also serves the
`absl` and `zlib` bindings of the imported `protobuf`). Use `"rebind"` to
point them at other, already imported repositories. When rebinding `absl` or
`zlib`, also remap `protobuf` to your own import of it with the same rebinds
(as [bundled.in.json](./bundled.in.json) does), so both use the same
libraries.

> [!IMPORTANT]
> Note that if you rebind the dependencies to libraries built from source, it
> is recommended to build them with the same toolchain (see [bundled.in.json](./bundled.in.json)).

**Example:** Import with a different toolchain and SSL dependency:

```jsonc
"imports": [
  { // ...
    "repos": [{
      "alias": "grpc",
      "remap": {"toolchain": "my-custom-toolchain"},
      "rebind": {"ssl": "my-ssl-built-with-mycustom-toolchain"}
    }]
  }
  // ...
]
```
