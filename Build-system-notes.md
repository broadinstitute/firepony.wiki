# Build system notes for Firepony

Firepony depends on specific revisions of a few uncommon packages. For this reason, we chose to have the build system download and build them for you inside the Firepony build directory.

This is achieved via CMake's ExternalProject module and requires a git client to be present. The build system itself should be smart enough to handle all of these dependencies, though it can sometimes fail.

## Boost

Gamgee (<https://github.com/broadinstitute/gamgee.git>) is a build-time dependency for Firepony and requires Boost in order to build. Since not all systems have a suitable version of Boost, Firepony can optionally download and build Boost automatically if needed.

This functionality is disabled by default, as Boost is a very big library and it's preferable to use the system version by default. If your system does not have a suitable version of Boost, you can set the CMake flag USE_SYSTEM_BOOST=0 to download and build Boost as part of the Firepony build.

## Intel Threading Building Blocks

The build system for Intel TBB is archaic and imposes some uncommon constraints on the host system. It has no way of selecting a compiler and will always use /usr/bin/gcc as the compiler. This creates problems on Ubuntu 12 (and possibly other distributions) since the default system compiler can not build TBB.

The fix for this problem is to make sure gcc 4.9 is the default system compiler when building Firepony.

Another problem is that TBB by default emits code that makes use of Intel's TSX extensions. The binutils version shipped with Ubuntu 12 does not support this extension, leading to assembler errors.

Firepony provides a fix in the form of a patch that is applied to the TBB tree at build time, which removes all usage of TSX instructions. To enable this fix, set the CMake flag FORCE_TSX_OFF=1.
