# Vectors
```math
𝐯⃗ 
```
Ordered List of elements that are part of a Vector Space.      
```math
⟮𝑣₁,𝑣₂,𝑣₃ .,. 𝑣ₙ⟯ ∈ 𝕌ⁿ
```


# Length , magnitude, norm
```math
|𝐯⃗|≔ \sqrt{∑ 𝑣ₙ² }
```


# Vector Space
Defined from an origin 
```math
𝟎⃗
```


# Unit vector

$𝐯̂$ :
* $|𝐯̂|=1$
* $𝐯̂∥𝐯⃗$


# Scaling 
$𝛂𝐯⃗$ :
* $| 𝛂𝐯⃗ |= 𝛂| 𝐯⃗ |$
* $𝛂𝐯⃗ ∥𝐯⃗$

# Adding 
𝐮⃗+𝐯⃗ = 𝐰⃗
*  𝐰ᵢ = 𝐮ᵢ+𝐯ᵢ

𝐮⃗,𝐯⃗,𝐰⃗∈ 𝕌ⁿ


# Vector Algebra 

𝐮⃗+𝐯⃗= 𝐯⃗+𝐮⃗

𝐮⃗+𝐯⃗+𝐰⃗ = 𝐮⃗+ (𝐯⃗+𝐰⃗) = (𝐮⃗+𝐯⃗)+𝐰⃗

𝐮⃗+ 𝟎⃗ = 𝐮⃗

𝐮⃗- 𝐮⃗ = 𝟎⃗ 

|𝐯⃗∣≥0

|𝐯⃗|=0⟷𝐯⃗= 𝟎⃗ 

|𝐯⃗∣= |-𝐯⃗∣

|𝐮⃗+𝐯⃗|≤ |𝐮⃗∣+|𝐯⃗∣

𝛼𝐯⃗ = 𝐯⃗𝛼

𝛼(𝛽𝐯⃗)= (𝛼𝛽)𝐯⃗

𝛼(𝐮⃗+𝐯⃗)= 𝛼𝐮⃗+𝛼𝐯⃗

(𝛼+𝛽)𝐯⃗ = 𝛼𝐯⃗+ 𝛽𝐯⃗

1𝐯⃗= 𝐯⃗

0𝐯⃗= 𝟎⃗
𝛼𝟎⃗= 𝟎⃗

𝐯⃗∕ 𝛼 = 𝐯⃗(1 ∕ 𝛼)

𝐯̂=𝐯⃗∕ |𝐯⃗|

# Space
𝕌ⁿ
- 𝟎⃗∈ 𝕌ⁿ
- 𝐯⃗ ∈ 𝕌ⁿ⟶ 𝛼𝐯⃗ ∈ 𝕌ⁿ
- 𝐮⃗,𝐯⃗∈ 𝕌ⁿ ⟶ [𝐮⃗+𝐯⃗]∈ 𝕌ⁿ
* Linear: [𝛼𝐮⃗+𝛽𝐯⃗]∈ 𝕌ⁿ
    * 𝛼,𝛽∈𝔸


# Region
𝕊ⁿ ⊂ 𝕌ⁿ

Subspace 𝕊ⁿ: Space conditions



# Spere
Equation of a Sphere.  
- Centre: $𝖢(h,k,l)$
- Point: $𝖯(x,y,z)$
```math
\color{Cyan}
(x-h)² + (y-k)² + (z-l)² = r²
```
```math
\color{Cyan}
|𝖯-𝖢| = r   ⠀⠀⠀𝖯,𝖢∈ℝⁿ ; r≥0 ∈ℝ
```

# Straight Line
Given a Point  $\color{BlueGreen} 𝖯(x_0,y_0,z_0)$ and a vector $\color{CornflowerBlue}𝐯⃗ = ⟨v_x, v_y, v_z⟩$
a line can be described  by the equations:
```math
\left\{\begin{matrix}
x = x_0 + v_x·t \\
y = y_0 + v_y·t \\
z = z_0 + v_z·t 
\end{matrix}\right.
```
Or in general
```math
\color{Cyan} 
ℒ⃗ = {\color{BlueGreen} 𝖯} + {\color{silver}t} · {\color{CornflowerBlue}𝐯⃗}
```


# Plane

Given a Point  $\color{BlueGreen} 𝖯_0(x_0,y_0,z_0)$ of the plane
and the ___Normal Vector___ to the surface $\color{LightBlue}𝐧⃗ = ⟨n_x, n_y, n_z⟩$
the Plane is defined by
```math
\color{SkyBlue}
a(x-x_0) + b(y-y_0) + c(z-z_0) = 0
```
If we call the Position Point $\color{ProcessBlue}𝖷(x,y,z)$ :
```math
\color{SkyBlue}
{ \color{LightBlue}𝐧⃗ } 
·
( 
{\color{ProcessBlue}𝖷}
-
{\color{BlueGreen} 𝖯_0}
)
= 0
```

# General Conic Equation
```math
\color{Emerald}
A·x^2 + C·y^2 + Dx + Ey + F = 0
```
- $A = 0$  OR  $C=0$ 
  - Parabola
- $A = C$ 
  - Circunference
- $sign(A) = sign(C)$ 
  - Elipse
- $sign(A) = -sign(C)$ 
  - Hiperbola
```math
\color{Emerald}
A·x^2 + Bxy + C·y^2 + Dx + Ey + F = 0
```
- $B^2 - 4AC = 0$ 
  - Parabola
- $B^2 - 4AC < 0$ 
  - Elipse
- $B^2 - 4AC > 0$ 
  - Hiperbola


With $\color{Cerulean}𝖥$ the fixed point, Focus,
$\color{NavyBlue}𝓁$ the straight line, Directrix,
and 
$\color{RedOrange}ℯ$ a factor called Excentricity, 
then
the set of all points $\color{ProcessBlue}𝑃$ such as
```math
\color{Cyan}
\frac{
 distance({\color{ProcessBlue}𝑃}, {\color{Cerulean}𝖥})
}{
 distance({\color{ProcessBlue}𝑃}, {\color{NavyBlue}𝓁})
}
= {\color{RedOrange}ℯ}
```
With:
- ${\color{RedOrange}ℯ} = 1$ for Parábolas
- ${\color{RedOrange}ℯ} < 1$ for Elipses 
- ${\color{RedOrange}ℯ} > 1$ for Hiperbola 