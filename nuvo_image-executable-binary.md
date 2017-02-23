### build

```bash
./build-ext
```

### ext/nuvo_image/CMakeLists.txt

```cmake
...
...

set(GIFLIB_CONFIGURE
        have_xmlto=no
        --enable-shared=no
        --prefix=${EXTERNAL_LIB_DIR}/giflib-5.1.4
)
ExternalProject_Add(
        giflib
        URL ${EXTERNAL_DIR}/giflib-5.1.4.tar.bz2
        SOURCE_DIR ${EXTERNAL_SRC_DIR}/giflib-5.1.4
        CONFIGURE_COMMAND ${EXTERNAL_SRC_DIR}/giflib-5.1.4/configure ${GIFLIB_CONFIGURE}
        BUILD_IN_SOURCE 1
)

...
...

if (UNIX AND NOT APPLE)
        add_dependencies(opencv mozjpeg)
endif ()

add_dependencies(opencv ffmpeg)
add_dependencies(nuvo_image giflib opencv)

...
...
```

### 구조

```
┌─────────────────────────────────┐
│ nuvo_image                      │
│                                 │
│ ┌──────────────────┐ ┌────────┐ │
│ │ libopencv        │ │ giflib │ │
│ │                  │ └────────┘ │
│ │ ┌─────────────┐  │            │
│ │ │ mozjpeg     │  │            │
│ │ └─────────────┘  │            │
│ │ ┌─────────────┐  │            │
│ │ │ libpng      │  │            │
│ │ └─────────────┘  │            │
│ │ ┌─────────────┐  │            │
│ │ │ libwebp     │  │            │
│ │ └─────────────┘  │            │
│ │ ┌─────────────┐  │            │
│ │ │ libtiff     │  │            │
│ │ └─────────────┘  │            │
│ │ ┌─────────────┐  │            │
│ │ │ libjasper   │  │            │
│ │ └─────────────┘  │            │
│ │ ┌─────────────┐  │            │
│ │ │ ffmpeg      │  │            │
│ │ │ ┌─────────┐ │  │            │
│ │ │ │ libx264 │ │  │            │
│ │ │ └─────────┘ │  │            │
│ │ └─────────────┘  │            │
│ └──────────────────┘            │
└─────────────────────────────────┘
```

### opencv 설정

```
-- General configuration for OpenCV 3.2.0 =====================================
--   Version control:               0.5.6
-- 
--   Platform:
--     Timestamp:                   2017-02-23T06:01:16Z
--     Host:                        Darwin 16.4.0 x86_64
--     CMake:                       3.7.2
--     CMake generator:             Unix Makefiles
--     CMake build tool:            /usr/bin/make
--     Configuration:               Release
-- 
--   C/C++:
--     Built as dynamic libs?:      YES
--     C++ Compiler:                /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++  (ver 8.0.0.8000042)
--     C++ flags (Release):         -fsigned-char -W -Wall -Werror=return-type -Werror=non-virtual-dtor -Werror=address -Werror=sequence-point -Wformat -Werror=format-security -Wmissing-declarations -Wmissing-prototypes -Wstrict-prototypes -Wundef -Winit-self -Wpointer-arith -Wshadow -Wsign-promo -Wno-narrowing -Wno-delete-non-virtual-dtor -Wno-unnamed-type-template-args -Wno-comment -fdiagnostics-show-option -Wno-long-long -Qunused-arguments -Wno-semicolon-before-method-body -fno-omit-frame-pointer -msse -msse2 -mno-avx -msse3 -mno-ssse3 -mno-sse4.1 -mno-sse4.2 -fvisibility=hidden -fvisibility-inlines-hidden -O3 -DNDEBUG  -DNDEBUG
--     C++ flags (Debug):           -fsigned-char -W -Wall -Werror=return-type -Werror=non-virtual-dtor -Werror=address -Werror=sequence-point -Wformat -Werror=format-security -Wmissing-declarations -Wmissing-prototypes -Wstrict-prototypes -Wundef -Winit-self -Wpointer-arith -Wshadow -Wsign-promo -Wno-narrowing -Wno-delete-non-virtual-dtor -Wno-unnamed-type-template-args -Wno-comment -fdiagnostics-show-option -Wno-long-long -Qunused-arguments -Wno-semicolon-before-method-body -fno-omit-frame-pointer -msse -msse2 -mno-avx -msse3 -mno-ssse3 -mno-sse4.1 -mno-sse4.2 -fvisibility=hidden -fvisibility-inlines-hidden -g  -O0 -DDEBUG -D_DEBUG
--     C Compiler:                  /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/cc
--     C flags (Release):           -fsigned-char -W -Wall -Werror=return-type -Werror=non-virtual-dtor -Werror=address -Werror=sequence-point -Wformat -Werror=format-security -Wmissing-declarations -Wmissing-prototypes -Wstrict-prototypes -Wundef -Winit-self -Wpointer-arith -Wshadow -Wsign-promo -Wno-narrowing -Wno-delete-non-virtual-dtor -Wno-unnamed-type-template-args -Wno-comment -fdiagnostics-show-option -Wno-long-long -Qunused-arguments -Wno-semicolon-before-method-body -fno-omit-frame-pointer -msse -msse2 -mno-avx -msse3 -mno-ssse3 -mno-sse4.1 -mno-sse4.2 -fvisibility=hidden -fvisibility-inlines-hidden -O3 -DNDEBUG  -DNDEBUG
--     C flags (Debug):             -fsigned-char -W -Wall -Werror=return-type -Werror=non-virtual-dtor -Werror=address -Werror=sequence-point -Wformat -Werror=format-security -Wmissing-declarations -Wmissing-prototypes -Wstrict-prototypes -Wundef -Winit-self -Wpointer-arith -Wshadow -Wsign-promo -Wno-narrowing -Wno-delete-non-virtual-dtor -Wno-unnamed-type-template-args -Wno-comment -fdiagnostics-show-option -Wno-long-long -Qunused-arguments -Wno-semicolon-before-method-body -fno-omit-frame-pointer -msse -msse2 -mno-avx -msse3 -mno-ssse3 -mno-sse4.1 -mno-sse4.2 -fvisibility=hidden -fvisibility-inlines-hidden -g  -O0 -DDEBUG -D_DEBUG
--     Linker flags (Release):
--     Linker flags (Debug):
--     ccache:                      NO
--     Precompiled headers:         NO
--     Extra dependencies:          -framework OpenCL /usr/local/opt/mozjpeg/lib/libjpeg.a /usr/local/lib/libwebp.dylib avformat x264 m avcodec swscale avutil avresample -framework VideoDecodeAcceleration bz2 -framework Cocoa -framework AVFoundation -framework CoreGraphics -framework CoreMedia -framework CoreVideo -framework QuartzCore -framework Accelerate
--     3rdparty dependencies:       libpng libtiff libjasper zlib
-- 
--   OpenCV modules:
--     To be built:                 core imgproc imgcodecs videoio
--     Disabled:                    calib3d features2d flann highgui ml objdetect photo shape stitching superres video videostab world
--     Disabled by dependency:      -
--     Unavailable:                 cudaarithm cudabgsegm cudacodec cudafeatures2d cudafilters cudaimgproc cudalegacy cudaobjdetect cudaoptflow cudastereo cudawarping cudev java python2 python3 ts viz
-- 
--   GUI: 
--     QT:                          NO
--     Cocoa:                       YES
--     OpenGL support:              NO
--     VTK support:                 NO
-- 
--   Media I/O: 
--     ZLib:                        build (ver 1.2.8)
--     JPEG:                        /usr/local/opt/mozjpeg/lib/libjpeg.a (ver )
--     WEBP:                        /usr/local/lib/libwebp.dylib (ver encoder: 0x020e)
--     PNG:                         build (ver 1.6.24)
--     TIFF:                        build (ver 42 - 4.0.2)
--     JPEG 2000:                   build (ver 1.900.1)
--     OpenEXR:                     NO
--     GDAL:                        NO
--     GDCM:                        NO
-- 
--   Video I/O:
--     DC1394 1.x:                  NO
--     DC1394 2.x:                  NO
--     FFMPEG:                      YES
--       avcodec:                   YES (ver 57.64.101)
--       avformat:                  YES (ver 57.56.101)
--       avutil:                    YES (ver 55.34.101)
--       swscale:                   YES (ver 4.2.100)
--       avresample:                YES (ver 3.1.0)
--     GStreamer:                   NO
--     OpenNI:                      NO
--     OpenNI PrimeSensor Modules:  NO
--     OpenNI2:                     NO
--     PvAPI:                       NO
--     GigEVisionSDK:               NO
--     Aravis SDK:                  NO
--     AVFoundation:                YES
--     V4L/V4L2:                    NO/NO
--     XIMEA:                       NO
--     gPhoto2:                     NO
-- 
--   Parallel framework:            GCD
-- 
--   Other third-party libraries:
--     Use IPP:                     NO
--     Use IPP Async:               NO
--     Use VA:                      NO
--     Use Intel VA-API/OpenCL:     NO
--     Use Lapack:                  YES (-framework Accelerate)
--     Use Eigen:                   YES (ver 3.3.2)
--     Use Cuda:                    NO
--     Use OpenCL:                  YES
--     Use OpenVX:                  NO
--     Use custom HAL:              NO
-- 
--   OpenCL:                        <Link with OpenCL library>
--     Link libraries:              -framework OpenCL
--     Use AMDFFT:                  NO
--     Use AMDBLAS:                 NO
-- 
--   Python 2:
--     Interpreter:                 /usr/local/bin/python2.7 (ver 2.7.13)
-- 
--   Python 3:
--     Interpreter:                 /usr/local/bin/python3 (ver 3.6)
-- 
--   Python (for build):            /usr/local/bin/python2.7
-- 
--   Java:
--     ant:                         NO
--     JNI:                         /System/Library/Frameworks/JavaVM.framework/Headers /System/Library/Frameworks/JavaVM.framework/Headers /System/Library/Frameworks/JavaVM.framework/Headers
--     Java wrappers:               NO
--     Java tests:                  NO
-- 
--   Matlab:                        Matlab not found or implicitly disabled
-- 
--   Tests and samples:
--     Tests:                       NO
--     Performance tests:           NO
--     C/C++ Examples:              NO
-- 
--   Install path:                  /Users/csjune/Projects/nuvo-image/ext/nuvo_image/external/src/opencv-3.2.0/../../lib/opencv-3.2.0
-- 
--   cvconfig.h is in:              /Users/csjune/Projects/nuvo-image/ext/nuvo_image/external/src/opencv-3.2.0
-- -----------------------------------------------------------------
```

- Ubuntu와 macOS 둘 다 최대한 똑같이 컴파일하도록 한다. macOS에서 컴파일이 정 안 되면 brew로 해당 라이브러리 설치한다.