# Library `re2` for the `jst` build system

Target definitions for building `re2` from source. By default, this
library is built with the system toolchain. To use a different toolchain
see [Repository Remapping](#repository-remapping) below.

To obtain a local installation, run:
```
jst install -o .local
```

## How to import this Repository

To import `re2` to your repository, add the following code to the *imports
section* of your `repos.in.json` and run `jst lock` to generate the final
repository lock-file

```jsonc
"imports": [
  {
    "source": "git",
    "branch": "re2/v2022-04-01",
    "url": "https://github.com/jst-build/imports-cc",
    "repos": [{"alias": "re2"}]
  },
  // ...
],
```

## Provided Targets

The provided targets are either producing an installation directory
(`{bin,lib,include}`) or a build dependency target, to be consumed via the
`deps` field of `//cc:binary` and `//cc:library` rules.

Available targets are:

- `ALL`/`INSTALL`: Installs the RE2 library into an installation-style
  tree.
- `re2`: Target for consuming RE2, a fast regular expression library, as
  a build dependency.

## General Configuration

|Variable|Description|
|-|-|
| `OS` | Operating system to build for. |
| `ARCH` | The underlying architecture. Taken as a default for `HOST_ARCH` and `TARGET_ARCH`. |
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

The toolchain for building this library can be changed by remapping the
`toolchain` repository during the import.

**Example:** Import with different toolchain:

```jsonc
"imports": [
  { // ...
    "repos": [{
      "alias": "re2",
      "remap": {"toolchain": "my-custom-toolchain"}
    }]
  }
  // ...
]
```