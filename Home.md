![DirectX Logo](https://github.com/Microsoft/DirectXMath/wiki/X_jpg.jpg)DirectXMath is an all inline SIMD C++ linear algebra library for use in games and graphics apps.

See [this post](https://blogs.msdn.microsoft.com/chuckw/2012/03/26/introducing-directxmath/).

# Documentation
The DirectXMath library is documented on [MSDN](https://msdn.microsoft.com/en-us/library/windows/desktop/hh437833.aspx).

# Instruction set
For x86/x64, DirectXMath makes use of SSE/SSE2 intrinsics. All x64 native CPUs are required to support SSE and SSE2. Windows 8.0 (32-bit) or later will not install without SSE/SSE2 support.

For ARM, DirectXMath makes use of ARMv7 ARM-NEON intrinsics. All Windows on ARM devices support ARM-NEON.

See [this post](https://blogs.msdn.microsoft.com/chuckw/2012/09/11/directxmath-sse-sse2-and-arm-neon/) for full details.

# Windows XP
The DirectXMath library is all inline and uses only Visual C++ intrinsics. Therefore, it is compatible with all version of Windows supported by Visual C++. There's no standard configuration that will put DirectXMath in the include path when using the ``v1x0_xp`` Platform Toolset, but you can add it manually. Keep in mind there are a number of other differences when doing DirectX development for Windows XP support. See [this post](https://blogs.msdn.microsoft.com/chuckw/2012/11/26/visual-studio-2012-update-1/).

#Additional content

[[Extensions]] - Advanced instruction set variants for DirectXMath  
[[SHMath]] - Spherical Harmonics math  
[[XDSP]] - Digital Signal Processing helper functions

[[Resources]]

# Related
See the _DirectX Tool Kit_'s [SimpleMath](https://github.com/Microsoft/DirectXTK/wiki/SimpleMath) wrapper for DirectXMath.