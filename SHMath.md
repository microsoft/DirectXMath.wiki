This is an implementation of the original D3DXMath library [spherical harmonics](https://en.wikipedia.org/wiki/Spherical_harmonics) math functions using DirectXMath.

See [this blog post](http://blogs.msdn.com/b/chuckw/archive/2012/07/28/spherical-harmonics-math.aspx) for more information and details.

# API
All functions are in the C++ namespace ``DirectX``

## XMSHEvalDirection
Evaluates the Spherical Harmonic basis functions. Equivalent to [D3DXSHEvalDirection](https://msdn.microsoft.com/en-us/library/windows/desktop/bb205448.aspx) function. 

## XMSHRotate
Rotates SH vector by a rotation matrix. Equivalent to the [D3DXSHRotate](https://msdn.microsoft.com/en-us/library/windows/desktop/bb204992.aspx) function. 

## XMSHRotateZ
Rotates the SH vector in the Z axis by an angle. Equivalent to the [D3DXSHRotateZ](https://msdn.microsoft.com/en-us/library/windows/desktop/bb205461.aspx) function. 

## XMSHAdd
Adds two SH vectors. Equivalent to the [D3DXSHAdd](https://msdn.microsoft.com/en-us/library/windows/desktop/bb205438.aspx) function. 

## XMSHScale
Scales a SH vector. Equivalent to the [D3DXSHScale](https://msdn.microsoft.com/en-us/library/windows/desktop/bb204994.aspx) function. 

## XMSHDot
Computes the dot product of two SH vectors. Equivalent to the [D3DXSHDot](https://msdn.microsoft.com/en-us/library/windows/desktop/bb205446.aspx) function. 

## XMSHMultiply, XMSHMultiply2/3/4/5/6
Computes the product of two functions represented using SH. Equivalent to [D3DXSHMultiply2](https://msdn.microsoft.com/en-us/library/windows/desktop/bb205454.aspx), [D3DXSHMultiply3](https://msdn.microsoft.com/en-us/library/windows/desktop/bb232906.aspx), [D3DXSHMultiply4](https://msdn.microsoft.com/en-us/library/windows/desktop/bb232907.aspx), [D3DXSHMultiply5](https://msdn.microsoft.com/en-us/library/windows/desktop/bb232908.aspx), and [D3DXSHMultiply6](https://msdn.microsoft.com/en-us/library/windows/desktop/bb232909.aspx).

## XMSHEvalDirectionalLight
Evaluates a directional light and returns spectral SH data. Equivalent to the [D3DXSHEvalDirectionalLight](https://msdn.microsoft.com/en-us/library/windows/desktop/bb204988.aspx) function. 

## XMSHEvalSphericalLight
Evaluates a spherical light and returns spectral SH data. Equivalent to the [D3DXEvalSphericalLight](https://msdn.microsoft.com/en-us/library/windows/desktop/bb205451.aspx) function. 

## XMSHEvalConeLight
Evaluates a light that is a cone of constant intensity and returns spectral SH data. Equivalent to the [D3DXSHEvalConeLight](https://msdn.microsoft.com/en-us/library/windows/desktop/bb204986.aspx) function. 

## XMSHEvalHemisphereLight
Evaluates a light that is a linear interpolant between two colors over the sphere. Equivalent to the [D3DXSHEvalHemisphereLight](https://msdn.microsoft.com/en-us/library/windows/desktop/bb204989.aspx) function. 

## SHProjectCubeMap
Projects a function represented in a cube map into spherical harmonics. Equivalent to the [D3DX11SHProjectCubeMap](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476300.aspx) function. 

> For DirectX 11, you must do ``#include <d3d11.h>`` before including ``#include <DirectXSH.h>``.

> For DirectX 12, you must do ``#include <d3d12.h>`` before including ``#include <DirectXSH.h>``.