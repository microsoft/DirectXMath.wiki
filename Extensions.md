These extensions are for use in 'guarded codepaths' where at runtime you would check for the instruction set support, and have a fallback if it's not present.

> These optimizations are included with DirectXMath 3.09 or later if you build with ``/arch:AVX`` and/or ``/arch:AVX2`` since such binaries do not have 'guarded codepaths'. Be sure to call ``XMVerifyCPUSupport`` early to validate that your system supports the required instruction sets.

# SSE3
``DirectXMathSSE3.h`` contains function variants for the [SSE3](http://en.wikipedia.org/wiki/SSE3) instruction set.

See [this post](https://walbourn.github.io/directxmath-sse3-and-ssse3/)

# SSSE3
``DirectXMathBE.h`` contains a vector endian-swap function which makes use of the [SSSE3](http://en.wikipedia.org/wiki/SSSE3) instruction set.

See [this post](https://walbourn.github.io/directxmath-sse3-and-ssse3/)

# SSE4
``DirectXMathSSE4.h`` contains a function variants for the [SSE4](http://en.wikipedia.org/wiki/SSE4), specifically SSE 4.1, instruction set.

See [this post](https://walbourn.github.io/directxmath-sse4-1-and-sse4-2/)

# AVX
``DirectXMathAVX.h`` contains function variants for the [AVX](http://en.wikipedia.org/wiki/Advanced_Vector_Extensions) instruction set.

See [this post](https://walbourn.github.io/directxmath-avx/)

# AVX2
``DirectXMathAVX2.h`` contains function variants for the [AVX](http://en.wikipedia.org/wiki/Advanced_Vector_Extensions) version 2 instruction set.

See [this post](https://walbourn.github.io/directxmath-avx2/)

# F16C
``DirectXMathF16C.h`` contains function variants for the [F16C](http://en.wikipedia.org/wiki/F16C) instruction set, which is also required for AVX2.

See [this post](https://walbourn.github.io/directxmath-f16c-and-fma/)

# FMA3
``DirectXMathFMA3.h`` contains function variants for the Intel [FMA3](http://en.wikipedia.org/wiki/FMA_instruction_set) instruction set, which is also required for AVX2.

See [this post](https://walbourn.github.io/directxmath-f16c-and-fma/)

# FMA4
``DirectXMathFMA4.h`` contains function variants for the AMD-specific [FMA4](http://en.wikipedia.org/wiki/FMA_instruction_set) instruction set.

See [this post](https://walbourn.github.io/directxmath-f16c-and-fma/)
