# Angles

| Circulo | Grados | Radians | Sin | Cos | Tan |
|---------|--------|---------|-----|-----|-----|
| 0    |  0º | 0   |   0 |    1 | 0 |
| 1/12 | 30º | π/6 | 1/2 | √3/2 | 1/√3 |
| 1/8  | 45º | π/4 | √2/2 | √2/2 | 1 |
| 1/6  | 60º | π/3 | √3/2 | 1/2 | √3 |
| 1/4  | 90º | π/2 | 1 | 0 | ∞ |

## Radians

<img 
src="https://upload.wikimedia.org/wikipedia/commons/4/4e/Circle_radians.gif" 
alt="Rad" 
 width="225" 
height="225" 
align="right"
style="background-color: white">



One radian is the distance from the centre to the arc of the circumference along the given arc.

Therefore, this relationship always applies:
```Matlab
𝑠 : Length of the arch
𝑟 : radius
𝜃 : angle in radians
𝑠 ＝ 𝜃·𝑟 
```
In a unit circle, where `𝑟:=1`, radians provide the length of the arch too. That's why when omitted radius we assume a unit circle.

In radians, tne complete circumference is defined to be
```Ada
𝜏 = 2𝜋 
```

***

# Trigonometric Functions

<img 
src="https://i.imgur.com/2AvSwEA.gif?noredirect" 
alt="Rad" 
 width="400" 
height="400" 
align="right"
style="background-color: white">

Given a unit circle located on the central axis, we can develop certain trigonometric functions in regard to the point (𝘹,𝘺) in the circle.
```matlab
sin 𝜃 = 𝘺/𝑟
cos 𝜃 = 𝘹/𝑟
tan 𝜃 = 𝘺/𝘹
csc 𝜃 = 𝑟/𝘺
sec 𝜃 = 𝑟/𝘹
cot 𝜃 = 𝘹/𝘺
```

<img 
src="https://halcanary.org/images/Circle-trig6.png" 
alt="NN" 
 width="288" 
height="188" 
align="right">

These functions have a 
[Period](https://github.com/JulTob/Mathematics/wiki/Fp.-Function-Properties#periodicity)
of `𝜏`.

Cosine and secant are 
[Even](https://github.com/JulTob/Mathematics/wiki/Fp.-Function-Properties#even)

Sine and Tangent are 
[Odd](https://github.com/JulTob/Mathematics/wiki/Fp.-Function-Properties#odd)

```Python
cos(a) = cos(–a)
sen(a) = –sen(–a)
```

*** 
# Trigonometric Coordinates

<img 
src="https://lh3.googleusercontent.com/proxy/OW7CdN1mM_-NP5YIAjtsB9bZA396GKX1CEoVbChoIKiVZydD7dDTwHarisFJLQnJ-VIazic9mEutQ7uDB7dwCA" 
alt="XY" 
 width="250" 
height="175" 
align="right"
style="background-color: white">


We can represent any point in the plane by the distance to the origin and the angle to a given axis (we assume x, generally)
```matlab
𝘺 = 𝑟 · sin 𝜃 
𝘹 = 𝑟 · cos 𝜃 
```

# Trigonometric Identities

By the pitagorean identity
```matlab
 𝑟² =  𝘹² + 𝘺²
```
 we know that:
```matlab
 1 =  sin² 𝜃 + cos² 𝜃 
```


## Angulos complementarios
```python
sin(π/2 - θ) = cos θ
cos(π/2 - θ) = sin θ
tan(π/2 - θ) = ctg θ
```


## Angulos Suplementarios
```python
sin(π - θ) =  sin θ
cos(π - θ) = -cos θ
tan(π - θ) = -tan θ
```

## Ángulo Recto
```python
sin(π/2 + θ) = cos θ
cos(π/2 + θ) = -sin θ
tan(π/2 + θ) = -ctg θ
```

## Ángulo Llano
```python
sin(π + θ) = -sen θ
cos(π + θ) = -cos θ
tan(π + θ) = tan θ
```

## Angulo doble
```python
sin(2θ) = 2·sinθ·cosθ
cos(2θ) = cos²θ - sin²θ
tan(2θ) = 2·tanθ
          / 1 tan²θ
```

## Angulo Mitad
```python
sin(θ/2) = 土√(1-cosθ) /2
cos(θ/2) = 土√(1+cosθ) /2
tan(θ/2) = 土√(1-cosθ) /√(1+cosθ)
```

# Trigonometry and Complex Numbers
Trigonometry and Complex Numbers work very nicely together.
It is important to remember Euler's Identiy.
```matlab
e( j θ) = cos θ + j  sin θ
```

# Other Identities
```matlab
cos(a+b) = cos a · cos b - sin a · sin b

Cos² (a) = (1 + cos (2 a) ) / 2
Sin² (a) = (1 - cos (2 a) ) / 2

sec²θ - tan²θ = 1
csc²θ - cot²θ = 1
```


Trigonometry 
△⌳⌲⍋⍙⎖⏅⏃▶︎▷▹◃▿▵△◭◮◬◢◣◤◥◸◹◺◿⦉⦊∆∇⊾⊴⊳⊲⊵⊿⋈⩥⩤⪦⪧⟓⟔⦛⦜⦝⦞⦟⦠⦡⦨⦩⦪⦫⦬⦭⦮⦯⦵⦶⧎⧋⧌⧍⧊⧡⧖⧨⧩⧬⧲╱╲°º۞⊙⊲⊳⊾⊿⌔⌳⌲⍋⍙◌○●◐◑◒◓◴◷◶◵⟁⟑⟳⟲⦛⦜⦝⦞⦟⦠⦡⦢⦧⦦⦥⦤⦣⦨⦩⦪⦫⦬⦭⦮⦯⦵⦶⦺⧡⩗⩘⪦⪧⪨⪩⬤⭘𓊍𓊎𖣔𖣐𖣓𖥞🌐📐📏📶🜁🜂🜃🜄🜳🝢◠◡◜◝◞◟◜◕◴◵◶◕◷◔◗◐◑◒◓◖◌❍◯⥀↺↻⏦⌮⌱⌓⌔⌒⌖⎊⌽⎋◢☸︎⌜⌝⌞⌟⎖〇⤽⤼⤺⤻⟲↺↻〜⦈⦇⦉⦊

Sin²θ + Cos²θ = 1

 Cos²θ - Sin²θ =  cos 2θ

Cos²θ =  (1+ cos 2θ )⁄₂