https://go.microsoft.com/fwlink/?LinkID=615560

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/8942/badge)](https://www.bestpractices.dev/projects/8942)

[![GitHub Release Date](https://img.shields.io/github/release-date/Microsoft/DirectXMath?style=for-the-badge)](https://github.com/microsoft/DirectXMath/releases/latest) [![Nuget](https://img.shields.io/nuget/dt/directxmath?label=NuGet%20Downloads&style=for-the-badge)](https://www.nuget.org/packages/directxmath/) [![GitHub (Pre-)Release Date](https://img.shields.io/github/release-date-pre/Microsoft/DirectXMath?color=a0a0a0&label=Prerelease&style=for-the-badge)](https://github.com/microsoft/DirectXMath/releases)

![GitHub last commit](https://img.shields.io/github/last-commit/Microsoft/DirectXMath?style=for-the-badge)
![Code size](https://img.shields.io/github/languages/code-size/Microsoft/DirectXMath?style=for-the-badge)
![Vcpkg Version](https://img.shields.io/vcpkg/v/directxmath?style=for-the-badge)

![Azure DevOps test suite VS 2019](https://img.shields.io/azure-devops/build/mscodehub/34502043-734f-4928-9e1c-06ef0dcbf905/2179?label=BUILD%20%28VS%202019%29&style=for-the-badge)
![Azure DevOps test suite VS 2022](https://img.shields.io/azure-devops/build/mscodehub/34502043-734f-4928-9e1c-06ef0dcbf905/2180?label=BUILD%20%28VS%202022%29&style=for-the-badge)
![GitHub Actions test suite VS 2022/VS2026](https://img.shields.io/github/actions/workflow/status/Microsoft/DirectXMath/test.yml?style=for-the-badge&label=BUILD%20(VS%202026))
![GitHub Actions native arm64 build](https://img.shields.io/github/actions/workflow/status/Microsoft/DirectXMath/arm64.yml?style=for-the-badge&label=BUILD%20(ARM64))

![GitHub Actions Workflow Ubuntu](https://img.shields.io/github/actions/workflow/status/Microsoft/DirectXMath/wsl.yml?style=for-the-badge&label=WSL%20(GCC%2012%2F13%2F14%20CLANG%2016%2F17%2F18))
![Azure DevOps test suite WSL](https://img.shields.io/azure-devops/build/mscodehub/34502043-734f-4928-9e1c-06ef0dcbf905/2184?label=BUILD%20%28WSL%20GCC%2011%29&style=for-the-badge)
![Azure DevOps test suite WSL](https://img.shields.io/azure-devops/build/mscodehub/34502043-734f-4928-9e1c-06ef0dcbf905/3624?label=BUILD%20%28WSL%20GCC%2013%29&style=for-the-badge)

![Azure DevOps test suite CMake](https://img.shields.io/azure-devops/build/mscodehub/34502043-734f-4928-9e1c-06ef0dcbf905/2181?label=BUILD%20%28CMake%29&style=for-the-badge)
![Azure DevOps test suite CMake 2022](https://img.shields.io/azure-devops/build/mscodehub/34502043-734f-4928-9e1c-06ef0dcbf905/2182?label=BUILD%20%28CMake%20VS%202022%29&style=for-the-badge)
![Azure DevOps test suite MinGW](https://img.shields.io/azure-devops/build/mscodehub/34502043-734f-4928-9e1c-06ef0dcbf905/2185?label=BUILD%20%28MinGW%29&style=for-the-badge)

![GitHub Actions Workflow Super-Linter](https://img.shields.io/github/actions/workflow/status/Microsoft/DirectXMath/lint.yml?style=for-the-badge&label=LINT)

![DirectX Logo](https://github.com/Microsoft/DirectXMath/wiki/X_jpg.jpg)DirectXMath is an all inline SIMD C++ linear algebra library for use in games and graphics apps.

See [this post](https://aka.ms/Kjp2dz).

# Headers

```cpp
#include <DirectXMath.h>
#include <DirectXCollision.h>
#include <DirectXColors.h>
#include <DirectXPackedVector.h>
```

# Namespace
All the functions in the library are in the **DirectX** C++ namespace. The packed vector types and functions are in the **DirectX::PackedVector** C++ namespace.

```cpp
using namespace DirectX;
```

# Documentation
The DirectXMath library is documented on [Microsoft Docs](https://docs.microsoft.com/windows/win32/dxmath/directxmath-portal).

> You can file PRs directly against the Microsoft Docs via the *Edit* button. The table-of-contents, overviews, and class descriptions are hosted on GitHub [win32](https://github.com/MicrosoftDocs/win32/tree/docs/desktop-src/dxmath), while the function reference is hosted on GitHub [sdk-api](https://github.com/MicrosoftDocs/sdk-api/tree/docs/sdk-api-src/content/directxmath).

# Windows SDK

The DirectXMath library is included in the Windows SDK starting with version 8.0. Therefore it is included with Visual C++ 2012 and later. For a full list versions, see [releases](https://github.com/Microsoft/DirectXMath/releases).

# NuGet
DirectXMath is also available on [NuGet](https://www.nuget.org/packages/directxmath).

# vcpkg
DirectXMath is available from [vcpkg](https://github.com/microsoft/vcpkg/tree/master/ports/directxmath).

```
vcpkg install directxmath
```

> As an all inline header, there is no library. You still need to install it for each build triplet you use. ``arm``, ``arm64``, ``x86``, ``x64``, ``windows``, ``windows-static``, ``windows-static-md``, and ``uwp`` triplets are supported.

For [Windows Subsystem for Linux](https://docs.microsoft.com/windows/wsl/install-win10), use:

```
./vcpkg install directxmath:x64-linux
```

```
./vcpkg install directxmath:arm64-linux
```

You can use VCPKG to install XDSP.h as well using the `xdsp` feature:

```
vcpkg install directxmath[xdsp]
```

You can use VCPKG to install Spherical Harmonics math using the `dx11` or `dx12` feature:

```
vcpkg install directxmath[dx12]
```

# Instruction set
For x86/x64, DirectXMath makes use of SSE/SSE2 intrinsics. All x64 native CPUs are required to support SSE and SSE2. Windows 8.0 (32-bit) or later will not install without SSE/SSE2 support.

For ARM, DirectXMath makes use of ARMv7 ARM-NEON intrinsics. All Windows on ARM devices support ARM-NEON and VFPv3.

For ARM64, DirectXMath makes use of ARMv8 ARM-NEON intrinsics. ARM-NEON and VFPv4 support is required for the ARM 64 architecture.

See [this blog series](https://walbourn.github.io/directxmath-sse-sse2-and-arm-neon/) for full details.

> Using ``_XM_NO_INTRINSICS_`` results in only C/C++ codepaths which should work on any architecture, but the library is not optimized for this case.

## Architecture switch

If you build with ``/arch:AVX`` (``-mavx`` or ``-mf16c`` on clang/LLVM) such that your binary requires Intel [Advanced Vector Extensions](https://wikipedia.org/wiki/Advanced_Vector_Extensions), DirectXMath 3.09 or later will make use of SSE3, SSE4.1, and AVX instructions.

> The primary benefit of building with ``/arch:AVX`` is the use of the [VEX prefix](https://wikipedia.org/wiki/VEX_prefix) in all generated SSE instructions.

If you build with ``/arch:AVX2`` (``-mavx2`` on clang/LLVM) such that your binary requires Intel Advanced Vector Extensions 2, DirectXMath 3.09 or later will make use of SSE3, SSE4.1, AVX, and F16C instructions.

> The compiler should make use of ``FMA3`` as appropriate when building with ``/arch:AVX2`` even without explicit use of the ``_mm_f*add_ps`` intrinsic. In DirectXMath 3.10 or later, ``XMVerifyCPUSupport`` will check for AVX2 and FMA3 instruction support when building with ``/arch:AVX2``.

# Windows XP

The DirectXMath library is all inline and uses only Visual C++ intrinsics. Therefore, it is compatible with all version of Windows supported by Visual C++. There's no standard configuration that will put DirectXMath in the include path when using the ``v1x0_xp`` Platform Toolset, but you can add it manually or make use of the [NuGet](https://www.nuget.org/packages/directxmath) package. Keep in mind there are a number of other differences when doing DirectX development for Windows XP support. See [this post](https://walbourn.github.io/visual-studio-2012-update-1/).

# Migrating code

Details on moving from XNAMath to DirectXMath are covered in [Code Migration from the XNA Math Library](https://docs.microsoft.com/windows/win32/dxmath/pg-xnamath-migration).

Moving from the legacy D3DX9/D3DX10 D3DXMath is covered in [Working with D3DXMath](https://docs.microsoft.com/windows/win32/dxmath/pg-xnamath-migration-d3dx).

# Math conventions

DirectX has historically used row-major matrices, row vectors, pre-multiplication, and left-handed coordinates. The DirectXMath library uses row-major matrices, and offers both left-handed (``LH``) and right-handed (``RH``) coordinate versions of the relevant matrix functions.

See [this blog post](https://seanmiddleditch.github.io/matrices-handedness-pre-and-post-multiplication-row-vs-column-major-and-notations/) for a detailed description of the convention choices, and the historic context for the DirectX vs. OpenGL differences in conventions.

# Calling convention

Be sure to read the [Microsoft Docs](https://docs.microsoft.com/windows/win32/dxmath/pg-xnamath-internals#calling-conventions) details on the calling convention types which are designed to deal with the various architectures and vector calling conventions. The best way to ensure you have them correct is to attempt to build your code with x86, x64, and ARM.

# Compiler support

Officially the library is supported with Microsoft Visual C++ 2019 (16.11) or later, clang/LLVM v12 or later, and GCC 10 or later. It should also compile with the Intel C++ and MinGW compilers.

When building with clang/LLVM or other GNU C compilers, the ``_XM_NO_XMVECTOR_OVERLOADS_`` control define is set because these compilers do not support creating operator overloads for the ``XMVECTOR`` type. You can choose to enable this preprocessor define explicitly to do the same thing with Visual C++ for improved portability.

To build for non-Windows platforms, you need to provide a ``sal.h`` header in your include path. You can obtain an open source version from [GitHub](https://raw.githubusercontent.com/dotnet/runtime/main/src/coreclr/pal/inc/rt/sal.h).

```
cd DirectXMath/Inc
wget https://raw.githubusercontent.com/dotnet/corert/master/src/Native/inc/unix/sal.h
```

With GCC, the SAL annotation preprocessor symbols can conflict with the GNU implementation of the Standard C++ Library. The workaround is to include the system headers before including DirectXMath:

```cpp
#include <algorithm>
#include <iterator>
#include <utility>

#include <format> // C++20 header

#include <DirectXMath.h>
```


## Intel Short Vector Math Library

In Visual Studio 2019, the Intel&reg; Short Vector Library is [now available](https://devblogs.microsoft.com/cppblog/msvc-backend-updates-in-visual-studio-2019-preview-2/) as part of the Visual C++ runtime libraries. In DirectXMath 3.16 or later, I make use of this library to replace the minimax approximations of various transcendental and other math functions listed below. With the GitHub, NuGet, and VCPKG versions this is enabled automatically, but can be disabled by defining the preprocessor symbol `_XM_DISABLE_INTEL_SVML_`. With the Windows 11 SDK, developers must **opt-in** by defining the preprocessor symbol `_XM_SVML_INTRINSICS_`.

For the x86/x64 platform, enabling the SVML makes the following DirectXMath functions into simple inline wrappers around the appropriate SVML function:

<table border=1>
 <tr><td>XMVectorExp2</td><td>_mm_exp2_ps</td><td></td><td>XMVectorLog2</td><td>_mm_log2_ps</td></tr>
 <tr><td>XMVectorExp10</td><td>_mm_exp10_ps</td><td></td><td>XMVectorLog10</td><td>_mm_log10_ps</td></tr>
 <tr><td>XMVectorExpE</td><td>_mm_exp_ps</td><td></td><td>XMVectorLogE</td><td>_mm_log_ps</td></tr>
 <tr><td>XMVectorPow</td><td>_mm_pow_ps</td></td><td><td>XMVectorSinCos</td><td>_mm_sincos_ps</td></tr>
 <tr><td>XMVectorSin<br />XMVectorSinEst</td><td>_mm_sin_ps</td><td></td><td>XMVectorCos<br />XMVectorCosEst</td><td>_mm_cos_ps</td></tr>
 <tr><td>XMVectorSinH</td><td>_mm_sinh_ps</td><td></td><td>XMVectorCosH</td><td>_mm_cosh_ps</td></tr>
 <tr><td>XMVectorTan<br />XMVectorTanEst</td><td>_mm_tan_ps</td><td></td><td>XMVectorTanH</td><td>_mm_tanh_ps</td></tr>
 <tr><td>XMVectorASin<br />XMVectorASinEst</td><td>_mm_asin_ps</td><td></td><td>XMVectorACos<br />XMVectorACosEst</td><td>_mm_acos_ps</td></tr>
 <tr><td>XMVectorATan<br />XMVectorATanEst</td><td>_mm_atan_ps</td><td></td><td>XMVectorATan2<br />XMVectorATan2Est</td><td>_mm_atan2_ps</td></tr>
</table>

> The Intel&reg; Short Vector Library routines are generally optimized for SSE/SSE2, SSE 4, and AVX selected at runtime. They are work well on both Intel and AMD CPUs. See the [Intel site](https://software.intel.com/content/www/us/en/develop/documentation/cpp-compiler-developer-guide-and-reference/top/compiler-reference/intrinsics/intrinsics-for-short-vector-math-library-operations/) for more information.

# Additional content

[[Implementation]] - Information on the DirectXMath coding style   
[[Extensions]] - Advanced instruction set variants for DirectXMath  
[[SHMath]] - Spherical Harmonics math  
[[XDSP]] - Digital Signal Processing helper functions  
[[Stereo3D]] - Stereo 3D matrix helper functions

# Related
See the _DirectX Tool Kit_'s [SimpleMath](https://github.com/Microsoft/DirectXTK/wiki/SimpleMath) wrapper for DirectXMath.

The ``XDSP.h`` header is included in the [XAudio2Redist](https://www.nuget.org/packages/Microsoft.XAudio2.Redist/) NuGet package.

# Support

For questions, consider using [Stack Overflow](https://stackoverflow.com/questions/tagged/directxmath) with the *directxmath* tag, or the [DirectX Discord Server](https://discord.gg/directx) in the *dx12-developers* or *dx9-dx11-developers* channel.

For bug reports and feature requests, please use GitHub [issues](https://github.com/microsoft/DirectXMath/issues) for this project.

# Security

The DirectXMath library functions are invoked by client code. While effort is made to validate parameters and arguments in code, the client code is responsible for validating any relevant user-input. For performance, much of the parameter validation is only done in debug builds with asserts.

This project is subject to Microsoft's Open Source [Security Policy](https://github.com/microsoft/DirectXMath/blob/main/SECURITY.md).

For a list of known vulnerabilities, see [GitHub](https://github.com/microsoft/DirectXMath/security/advisories).

A [minisign](https://jedisct1.github.io/minisign/) signature file is attached to the GitHub release. To verify the signature, download the `.minisig` file and `.zip` and run:

```
winget install --id jedisct1.minisign -e
minisign -Vm DirectXMath-???.zip -P RWTzwEYN1MsFqkM7jZSD40qno+B4scRpbEYkiAvP6fpEE1D+r/IA9Dqc
```

# Contributing

This project welcomes contributions and suggestions. Most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

When you submit a pull request, a CLA bot will automatically determine whether you need to provide a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions provided by the bot. You will only need to do this once across all repos using our CLA.

Tests for new features should also be submitted as a PR to the [Test Suite](https://github.com/walbourn/directxmathtest/wiki) repository.

Information on coding-style can be found [[here|Implementation]].

# Code of Conduct

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

# Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general).

Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos are subject to those third-party's policies.

# Governance

This project currently runs on a 'single-maintainer' governance model run by Chuck Walbourn. Contributions and participation from others is encouraged, but over the years it's mostly been a solo project.

# Credits

The xboxmath library was originated by Matt Bronder with contributions from Sakphong Chanbai and David Hefner for the Xbox 360.

The xnamath library for the DirectX SDK and Xbox XDK was the work of Chuck Walbourn and Becky Heineman based on xboxmath, with contributions from Jeremy Gup, Dan Haffner, Matt Lee, Casey Meekhof, Rich Sauer, Jason Strayer, and Xiaoyue Zheng.

The DirectXMath library for the Windows SDK and Xbox One XDK is the work of Chuck Walbourn based on xnamath, with contributions from Darren Anderson, Matt Lee, Aaron Rodriguez Hernandez, Yuichi Ito, Reza Nourai, Rich Sauer, and Jason Strayer.

Thanks to Dave Eberly for his contributions particularly in improving the transcendental functions.

Thanks to Bruce Dawson for his help with the rounding functions.

Thanks to Andrew Farrier for the fixes to ``XMVerifyCPUSupport`` to properly support clang.

Thanks to Scott Matloff for his help in getting the library updated to use Intel SVML for VS 2019.

# Further reading

[[Resources]]
