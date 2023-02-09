## Architecture

## Emulator Hosts

## Emulator Ports

In most cases the emulator libraries (`clemens_65816` and others) require little to no changes between platforms.   These libraries were written in 'C' with minimal cross-platform libraries that are contained in the [`external/`](https://github.com/samkusin/clemens_iigs/tree/main/external) directory.  Most of the necessary changes between platforms were related to issues between MSVC, GCC and Clang warning tolerance.

The *Clemens IIGS* emulator application `clemens_iigs` was built with some cross-platform libraries via source.  These libraries are in [`host/ext`](https://github.com/samkusin/clemens_iigs/tree/main/host/ext).   For the most part they support Windows, Linux, macOS and iOS.

Officially the *Clemens IIGS* Emulator supports Windows (10, 11) and 64-bit Linux.   MacOS is in the works.

Below are steps required to port the `Clemens IIGS` host application.

### Steps

#### clem_host_platform.h 

* Implement functions defined in [clem_host_platform.h](https://github.com/samkusin/clemens_iigs/blob/main/host/clem_host_platform.h)
* The implementation goes in  [host/platform](https://github.com/samkusin/clemens_iigs/tree/main/host/platform)

#### clem_display.cpp

* Add a build configuration entry [CMakeLists.txt](https://github.com/samkusin/clemens_iigs/blob/main/host/CMakeLists.txt)

* Add a build configuration entry [CMakeLists.txt](https://github.com/samkusin/clemens_iigs/blob/main/host/CMakeLists.txt)

Note the below section.  If the platform requires a new rendering backend, add the appropriate definition and library references in the `CMakeLists.txt` section below.

```
if(CMAKE_SYSTEM_NAME STREQUAL "Windows")
    target_compile_definitions(clemens_iigs PRIVATE CK3D_BACKEND_D3D11)
elseif(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    target_compile_definitions(clemens_iigs PRIVATE CK3D_BACKEND_GL)
    target_link_libraries(clemens_iigs PRIVATE asound X11 Xi Xcursor GL dl pthread uuid)
else()
    target_compile_definitions(clemens_iigs PRIVATE CK3D_BACKEND_GL)
endif()
```