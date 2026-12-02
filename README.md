# ghidorah-io

ghidorah-io is a library for opening audio devices and transferring playback and
capture audio through callbacks. It provides a C ABI shared library and a
header-only C++17 layer over the same operations.

ghidorah-io is available for Windows x86_64, where the WASAPI backend supports
audio devices. Tests can supply the test backend as a C++ object to simulate
device lists, audio callbacks, device failures, and recovery without opening an
audio device. Support for other operating systems will be defined together with
their audio backends.

The test backend can hold an endpoint's next open or reopen, wait for the call
to arrive, and release it while other running devices continue audio callbacks.
These operations (`hold_open`, `wait_open_held`, `release_open` in C++, or the
corresponding `ghio_test_backend_*` C functions) require ghidorah-io **0.1.2 or
later**. They keep ABI version 1. Follow the public header's concurrency rules
and release/join the held call before destroying devices, contexts or the backend.

Additional backends can be loaded at runtime from shared libraries with
`ghio_context_load_backend` or `ghio_context_create_with_backend`. A backend
implements the C function table declared in `ghidorah_io/backend.h`; the SDK
includes the header and its specification, `share/doc/ghidorah-io/backend.md`.

## Get the SDK

SDK archives are distributed through
[GitHub Releases](https://github.com/sync-dev-org/ghidorah-io/releases). Download
the Windows x86_64 archive and extract it to a directory of your choice. The
archive contains:

| Path | Contents |
| --- | --- |
| `include/ghidorah_io/ghidorah_io.h` | C API and ABI version |
| `include/ghidorah_io/ghidorah_io.hpp` | Header-only C++17 layer |
| `include/ghidorah_io/detail/` | Headers used by the C++ layer |
| `include/ghidorah_io/backend.h` | C function table for backends loaded at runtime |
| `share/doc/ghidorah-io/backend.md` | Backend function table specification |
| `bin/ghidorah-io-1.dll` | Windows shared library for ABI version 1 |
| `lib/ghidorah-io.lib` | Windows import library |
| `lib/cmake/ghidorah-io/` | CMake package configuration |
| `licenses/LICENSE` | ghidorah-io MIT License |

Any bundled third-party components include their required license and notice
files in `licenses/`.

## Use with CMake

Add the extracted SDK directory to `CMAKE_PREFIX_PATH` when configuring your
application:

```sh
cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/sdk
cmake --build build --config Release
```

Use the package `ghidorah-io` and the target `ghidorah::io` in your application's
`CMakeLists.txt`:

```cmake
find_package(ghidorah-io CONFIG REQUIRED)

add_executable(audio_client main.cpp)
target_compile_features(audio_client PRIVATE cxx_std_17)
target_link_libraries(audio_client PRIVATE ghidorah::io)
```

The C API is declared in `<ghidorah_io/ghidorah_io.h>`. Include
`<ghidorah_io/ghidorah_io.hpp>` to use the C++ layer and its device owners and
callback adapters.

### Check ABI compatibility

Check the headers against the loaded library before passing structured inputs
to the C API. For example, `main.cpp` can check compatibility as follows:

```cpp
#include <ghidorah_io/ghidorah_io.h>

int main() {
    return ghio_check_abi(GHIO_ABI_VERSION) == GHIO_SUCCESS ? 0 : 1;
}
```

`ghio_check_abi` returns `GHIO_ABI_MISMATCH` when the ABI versions differ. The
C++ context creation operation also performs this check. `GHIO_ABI_VERSION` is
the ABI version; release versions are tracked separately.

### Make the shared library available at runtime

On Windows, place `bin/ghidorah-io-1.dll` beside your application's executable,
or arrange for the SDK's `bin` directory to be in the process's DLL search path
before loading the library. The import library `lib/ghidorah-io.lib` is used
when linking; the DLL must also be available at runtime. The `-1` in the DLL name
identifies ABI version 1.

## Conan recipe options

The Conan recipe packages the C library and C++ headers together. It provides
two options:

| `from_source` | `shared` | Result |
| --- | --- | --- |
| `False` | `True` | Use a prebuilt shared library from the SDK |
| `True` | `True` | Build a shared library from source |
| `True` | `False` | Build a static library from source |
| `False` | `False` | Rejected: the SDK contains shared libraries only |

To build a static library, select `from_source=True` and `shared=False`.
Building from source requires access to the source repository. All supported
combinations provide the same public headers, CMake package `ghidorah-io`, and
target `ghidorah::io`. For static builds, the target supplies the
`GHIDORAH_IO_STATIC` compile definition to consumers. Load or link only one
instance of ghidorah-io in a process.

## License

ghidorah-io is distributed under the [MIT License](LICENSE). Include the license
and any applicable third-party notices when redistributing the library or
headers.
