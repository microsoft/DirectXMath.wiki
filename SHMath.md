This is an implementation of the original D3DXMath library [spherical harmonics](https://wikipedia.org/wiki/Spherical_harmonics) math functions using DirectXMath.

See [this blog post](https://walbourn.github.io/spherical-harmonics-math/) for more information and details.

# API
All functions are in the C++ namespace ``DirectX``

## XMSHEvalDirection
Evaluates the Spherical Harmonic basis functions. Equivalent to [D3DXSHEvalDirection](https://docs.microsoft.com/windows/win32/direct3d9/d3dxshevaldirection) function. 

## XMSHRotate
Rotates SH vector by a rotation matrix. Equivalent to the [D3DXSHRotate](https://docs.microsoft.com/windows/win32/direct3d10/d3d10-d3dxshrotate) function. 

## XMSHRotateZ
Rotates the SH vector in the Z axis by an angle. Equivalent to the [D3DXSHRotateZ](https://docs.microsoft.com/windows/win32/direct3d9/d3dxshrotatez) function. 

## XMSHAdd
Adds two SH vectors. Equivalent to the [D3DXSHAdd](https://docs.microsoft.com/windows/win32/direct3d9/d3dxshadd) function. 

## XMSHScale
Scales a SH vector. Equivalent to the [D3DXSHScale](https://docs.microsoft.com/windows/win32/direct3d10/d3d10-d3dxshscale) function. 

## XMSHDot
Computes the dot product of two SH vectors. Equivalent to the [D3DXSHDot](https://docs.microsoft.com/windows/win32/direct3d9/d3dxshdot) function. 

## XMSHMultiply, XMSHMultiply2/3/4/5/6
Computes the product of two functions represented using SH. Equivalent to [D3DXSHMultiply2](https://docs.microsoft.com/windows/win32/direct3d9/d3dxshmultiply2), [D3DXSHMultiply3](https://docs.microsoft.com/windows/win32/direct3d9/d3dxshmultiply3), [D3DXSHMultiply4](https://docs.microsoft.com/windows/win32/direct3d9/d3dxshmultiply4), [D3DXSHMultiply5](https://docs.microsoft.com/windows/win32/direct3d9/d3dxshmultiply5), and [D3DXSHMultiply6](https://docs.microsoft.com/windows/win32/direct3d9/d3dxshmultiply6).

## XMSHEvalDirectionalLight
Evaluates a directional light and returns spectral SH data. Equivalent to the [D3DXSHEvalDirectionalLight](https://docs.microsoft.com/windows/win32/direct3d10/d3d10-d3dxshevaldirectionallight) function. 

## XMSHEvalSphericalLight
Evaluates a spherical light and returns spectral SH data. Equivalent to the [D3DXEvalSphericalLight](https://docs.microsoft.com/windows/win32/direct3d9/d3dxshevalsphericallight) function. 

## XMSHEvalConeLight
Evaluates a light that is a cone of constant intensity and returns spectral SH data. Equivalent to the [D3DXSHEvalConeLight](https://docs.microsoft.com/windows/win32/direct3d10/d3d10-d3dxshevalconelight) function. 

## XMSHEvalHemisphereLight
Evaluates a light that is a linear interpolant between two colors over the sphere. Equivalent to the [D3DXSHEvalHemisphereLight](https://docs.microsoft.com/windows/win32/direct3d10/d3d10-d3dxshevalhemispherelight) function. 

## SHProjectCubeMap
Projects a function represented in a cube map into spherical harmonics. Equivalent to the [D3DX11SHProjectCubeMap](https://docs.microsoft.com/windows/win32/direct3d11/d3dx11shprojectcubemap) function. 

> For DirectX 11, you must do ``#include <d3d11.h>`` before ``#include <DirectXSH.h>``.

> For DirectX 12, you must do ``#include <d3d12.h>`` before ``#include <DirectXSH.h>``.