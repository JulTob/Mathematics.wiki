# Derivadas

# Cálculo Diferencial
Esta es la segunda rama más importante del cálculo, y se basa en la idea de derivada. Esta surgió de del problema de hallar la tangente en un punto de una curva. En cada uno de sus puntos la curva tiene una dirección que viene determinada por la tangente. En los puntos donde existe un máximo y un mínimo la  tangente ha de ser horizontal, por tanto se puede descubrir la localización de los máximos y mínimos de una función hallando las tangentes horizontales. Pero, ¿cómo sabemos la dirección de la tangente en un punto cualquiera de la función? Como respuesta a esta cuestión surge la derivada.
¿Pero que puñetas tiene esto que ver con las integrales? ¿El área con la tangente? Es complicado… Poco a poco.
Otra de las utilidades de la derivada fue el cálculo de velocidades, que desarrolló newton, o el estudio de la variación

# Primera Derivada
La primera derivada de `ƒ(x)` se considera como `la razón de cambio`, `gradiente`, o `inclinación`, o la razón de cambio de `y` cuando cambiamos `x`.
```Ada
Leibniz Notation

 𝖽 ƒ(x)
＿＿＿＿＿    
 𝖽ｘ

 𝖽 ƒ(x) ∶ 𝖽ｘ


Newton Notation
ẏ  

```

## Definición 
```Matlab
 𝖽 ƒ(x)
＿＿＿＿＿
 𝖽ｘ

=
Lim    ƒ(𝑥 + Δ𝑥)
Δ𝑥➝𝟢  ＿＿＿＿＿＿
         Δ𝑥
=
Lim   Δƒ(𝑥)
Δ𝑥➝𝟢 ＿＿＿＿
       Δ𝑥
  
```
Alternativamente
```Matlab

Lim    ƒ(𝑥 + Δ𝑥/2) - ƒ(𝑥 - Δ𝑥/2) 
Δ𝑥➝𝟢  ∶  Δ𝑥
        
---

Lim    ƒ(𝑥 + Δ𝑥) - ƒ(𝑥 - Δ𝑥) 
Δ𝑥➝𝟢  ∶  Δ𝑥
```

# Exponente
```
 ｘ
℮

   ｘ
𝖽 ℮
⸻
𝖽ｘ

=======

  ｘ+ ∆ｘ    ｘ
℮        - ℮
⸻⸻⸻  ∆ｘ→0
∆ｘ

=========

  ｘ    ∆ｘ    ｘ
 ℮  • ℮     -℮
⸻⸻⸻⸻  ∆ｘ→0
∆ｘ

=
   ｘ⎛   ∆ｘ   ⎞
 ℮   ⎝ ℮    -𝟏⎠
⸻⸻⸻⸻⸻  ∆ｘ→0
 ∆ｘ

=
  ｘ ⎛   ∆ｘ   ⎞
 ℮   ⎝ ℮   -𝟏 ⎠
⸻⸻⸻⸻  ∆ｘ→0
∆ｘ

==LHopital ∆ｘ ==

=
  ｘ⎛   ∆ｘ              ⎞
 ℮  ⎝ ℮     (eddx-1) -𝟏 ⎠
⸻⸻⸻⸻⸻⸻  ∆ｘ→0
    1 



```

# Lista de Derivadas
```Python
d(c) = 0

d(xⁿ) = n•xⁿ⁻¹

d(c• f(x) ) = c d(f(x))

d(f(x)ⁿ) = n•f(x)ⁿ⁻¹ d(f(x))

d( f•g) = f•g’ + f’•g

```

