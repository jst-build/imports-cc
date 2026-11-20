# Library `gtest` for the `jst` build system

Target definitions for building `gtest` (GoogleTest, including
GoogleMock) from source. By default, this library is built with the
system toolchain. To use a different toolchain see [Repository
Remapping](#repository-remapping) below.

To obtain a local installation, run:
```
jst install -o .local
```

## How to import this Repository

To import `gtest` to your repository, add the following code to the
*imports section* of your `repos.in.json` and run `jst lock` to generate the
final repository lock-file

```jsonc
"imports": [
  {
    "source": "git",
    "branch": "gtest/v1.17.0",
    "url": "https://github.com/jst-build/imports-cc",
    "repos": [{"alias": "gtest"}]
  },
  // ...
],
```

## Provided Targets

The provided targets are either producing an installation directory
(`{bin,lib,include}`) or a build dependency target, to be consumed via the
`deps` field of `//cc:binary` and `//cc:library` rules.

Available targets are:

- `ALL`/`INSTALL`: Installs the GoogleTest libraries into an
  installation-style tree.
- `gtest`: The gtest C++ test framework, for consumption as a build
  dependency.
- `gtest_main`: gtest's default `main()` entry point. Link this in
  addition to `gtest` for test binaries that don't define their own
  `main()`.
- `gmock`: The gmock C++ mocking framework, built on top of gtest, for
  consumption as a build dependency.
- `gmock_main`: gmock's default `main()` entry point, which also
  initializes gtest. Link this in addition to `gmock` for test binaries
  that don't define their own `main()`.

## General Configuration

|Variable|Description|
|-|-|
| `OS` | Operating system to build for. |
| `ARCH` | The underlying architecture. Is taken as a default for `HOST_ARCH` and `TARGET_ARCH`. |
| `TARGET_ARCH` | The architecture for which to build the binary. |
| `TOOLCHAIN_CONFIG` | The toolchain configuration. Use field `FAMILY` to specify the compiler family. |
| `DEBUG` | Either `true` to build the debug version, or a map enabling and configuring the debug version. |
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

The toolchain for building this library can be changed by remapping the
`toolchain` repository during the import.

**Example:** Import with different toolchain:

```jsonc
"imports": [
  { // ...
    "repos": [{
      "alias": "gtest",
      "remap": {"toolchain": "my-custom-toolchain"}
    }]
  }
  // ...
]
```
