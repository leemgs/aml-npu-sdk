<p align="center">
  <img src="assets/repo-logo.svg" alt="aml-npu-sdk logo" width="100%">
</p>


## aml-npu-sdk

* https://www.khadas.com/post/npu-toolkit-v6-4-0-10-for-vim3---vim3l-released
* http://www.mediafire.com/file/fm9gf6sq8mzs256/aml_npu_sdk_6.4.0.10.7z/file

Prebuilt Amlogic / VeriSilicon NPU SDK (version **6.4.0.10**, from the Khadas
NPU toolkit for VIM3 / VIM3L) packaged with CMake so the headers, shared
libraries and VX kernel sources can be installed system-wide together with a
pkg-config file (`aml-npu-sdk.pc`, "Amlogic Verisilicon NPU SDK Library").
There is no source code to compile: the libraries are binary blobs.

## Directory structure

```
.
├── CMakeLists.txt          # install rules + pkg-config generation
├── aml-npu-sdk.pc.in       # pkg-config template
├── include/                # CL/ (OpenCL), HAL/ (Vivante gc_hal), VX/ (OpenVX + Vivante extensions)
├── lib32/                  # 32-bit ARM libraries (libOpenVX, libOpenVXU, libovxlib, libGAL, libVSC, libCLC, ...)
├── lib64/                  # 64-bit libraries (same set) and galcore.ko kernel module
├── nngpu_kernels/          # *.vx NN kernels (GPU path)
├── nnvxc_kernels/          # *.vx NN kernels (VXC path)
├── ovx12_vxcKernels/       # *.vx OpenVX 1.2 VXC kernels
├── packaging/              # aml-npu-sdk.spec (RPM) and aml-npu-sdk.manifest
└── LICENSE                 # GPL-2.0
```

## Requirements

* CMake 2.8 or later
* An Amlogic board with the VeriSilicon NPU (e.g. Khadas VIM3 / VIM3L) to use the libraries

## Build / install

```bash
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr          # add -DARCH=arm to install lib32/ instead of lib64/
make install
pkg-config --libs --cflags aml-npu-sdk
```

What gets installed:

* `lib64/*.so` (or `lib32/*.so` when `ARCH` is `arm`) → `${LIBDIR}`
* `include/**/*.h` and the three `*_kernels` directories → `${INCDIR}`
* `aml-npu-sdk.pc` → `${PCDIR}`

The `galcore.ko` kernel module in `lib64/` is not installed by CMake.

## Configuration

CMake variables (all optional): `CMAKE_INSTALL_PREFIX`, `ARCH`, `FULLVER`,
`BINDIR`, `LIBDIR`, `PCDIR`, `INCDIR`. Defaults: `LIBDIR=${prefix}/lib`,
`PCDIR=${prefix}/lib/pkgconfig`, `INCDIR=${prefix}/include/aml-npu-sdk`,
`FULLVER=6.4.0.10`.

The generated pkg-config file links with
`-lOpenVX -lOpenVXU -lCLC -lVSC -lGAL -lm -lrt`.

## Tests

There are no tests. `cmake ..` configures successfully on a host and generates
`aml-npu-sdk.pc`.

## License

GPL-2.0, see `LICENSE`. The prebuilt binaries come from the vendor SDK.
