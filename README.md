# libsilk
This filter decodes SILK speech files (.silk, .slk, with the header "#!SILK_V3"), such as the voice messages of WeChat and QQ, to mono 16-bit sound at 24 kHz, with the SILK SDK of Skype. This is not the SILK carried inside Opus: the two streams differ by their frame header.

## Credits

* The SILK SDK decodes the speech. It is by Skype Limited, and its sources are kept by [silk-v3-decoder](https://github.com/kn007/silk-v3-decoder). Licence: BSD of three clauses, without any patent right.
* [GPAC](https://github.com/gpac/gpac), by Telecom Paris, is the framework of the filter. Licence: LGPL 2.1 or later.

## Requirements

[CMake](https://cmake.org/) is used as a build system. To install it, follow
[Debian build instructions](developing_in_debian.md).

[Emscripten SDK](https://emscripten.org/) is required for building
WebAssembly artifacts. To install it, follow the
[Download and Install](https://emscripten.org/docs/getting_started/downloads.html)
guide:

```bash
cd $OPT

# Get the emsdk repo.
git clone https://github.com/emscripten-core/emsdk.git

# Enter that directory.
cd emsdk

# Download and install the latest SDK tools.
./emsdk install latest

# Make the "latest" SDK "active" for the current user. (writes ~/.emscripten file)
./emsdk activate latest
```

## Building the accessor

```bash
# Setup EMSDK and other environment variables. In practice EMSDK is set to be
# $OPT/emsdk.
source $OPT/emsdk/emsdk_env.sh

# Assuming you are in the root level of the cloned repo :
emcmake cmake .
emmake make
```

Once built, you can use and distribute libsilk_1.wasm with your universal tags.

## Documentation

For more details, please visit our documentation at https://bevara.com/documentation/develop/.
