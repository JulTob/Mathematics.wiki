[<img 
src="https://img.youtube.com/vi/CI-G9_bTKuw/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/CI-G9_bTKuw)

# Functions

___Functions___ are the most util tool to model Real-World phenomena.  

They are _rules_ that relate different concepts together. 

With this tool, we can find a value for a concept as related to another (usually easier to find) concept.

###  A ___function___ $\color{#5BC0EB}f$ is a $\color{#FF7700}rule$ that assigns for every element $\color{#5BC0EB}x$ in a set $\color{#B2DBBF}𝔸$ exactly __one__ element $\color{#5BC0EB}f(x)$ in a set $\color{#B2DBBF}𝔹$.
 
```math
\color{#5BC0EB}
function(x) = y
```
 
```math
\color{#8EECF5}
𝕏 \xrightarrow{𝑓} 𝕐
```
```math
\color{#90DBF4}
𝑓:⠀𝕏 ⟶ 𝕐
```

A rule that binds elements of the set 𝕏 to elements of the set 𝕐 is called “a function from 𝕏 to 𝕐.” 𝕏 is usually called the domain and 𝕐 is the co-domain or target set of the function.

With this function, we can model and predict any phenomenon. 

- Hight related to age
- Cost of transport related to weight in the post office. 
- Temperature as measured over time. 
- Area of a circle as dependent on the Radius. 

$f(x)$ is read as " $f$ of $x$ ", " $f$ in $x$ ", and is defined "value of $f$ in $x$ ", or "image of $x$ under $f$ ".

[<img src="https://img.youtube.com/vi/ORcMsKGzW3s/0.jpg"
width = 300 align="right">](https://youtu.be/ORcMsKGzW3s)

> A good example is a line of kids in an ice cream shop. In this scenario, let's say a class is invited by the teacher because they are excellent students, each kid can choose a ball of ice cream of their favorite flavor, but only one ball of a flavor (because its still a teacher's salary, and if they could pick two it would ___NOT___ be a function).
>
> In this scenario the function is "pick your favorite flavor": $\color{#90DBF4}f:= favorite()$


##  Images
Let us assume that $\color{#FBF8CC}x_i$ is an element of the set $\color{#FBF8CC}𝕏$ 

The element in $\color{#B9FBC0}𝕐$ that corresponds to $\color{#FBF8CC}x_i$  when put through $\color{#CFBAF0}𝑓$ is called " $\color{#FBF8CC}x_i$'s image under $\color{#CFBAF0}𝑓$ in $\color{#B9FBC0}𝕐$" or " $\color{#B9FBC0}𝑓(x_i)$ " or  " $\color{#B9FBC0}y_i$ "


## Domain & Range

We call the base parameter we can know, control, or find easily as the ___independent variable___. All the possible values for this are the ___Domain___ of the function. Is the set $𝔸$ in the definition. 

The Range of the function is the set $𝔹$, of all possible values for $f(x)$. 

A Co-Domain is a set that contains $𝔹$, for example, $ℝ$ is the Codomain of $x^2$, but the range is $[0,∞[$.

```math
Range(f) = ｛f(x) | x ∈ 𝔸｝
```
In this view, we can see that $x$ is an arbitrary value, or ___independent___, while the $f(x)$ value is fixed as $x$ is determined, or ___dependent___.

We can see a function as a __machine__. We input $x$ with values from $𝔸$ , and going through the black box of $f$ it comes in the other end transformed $f(x)$ into the $𝔹$ set.

```mermaid
flowchart LR

 X(x Domain)
 F[f]
 Y(y Range)
 
 X-.->F
 F-.->Y
```


> In our ice-cream shop, the Domain is the group of Kids $\color{#FBF8CC}｛Alice, Bob, Charlie, Daniela, Erik...｝$ the ___Domain___ of the function.  
> The Range of the function is the different Ice⠀Cream⠀Flavors $\color{#B9FBC0}｛Vanilla, Chocolate, Strawberry, Pistachio, Stracciatella...｝$" . We also call all available ice-creams in the shop, the __co-domain__.
> Also, because Alice's favorite flavor is Strawberry, then the ___Image___ of the value $Alice$ is $f(Alice)= Strawberry$



# Onto Functions
We say a function is _onto_ if all the Co-Domain is also the Image. We can say that all values of $𝕐$  are used as $f(𝕏)$

# One-To-One Functions
A function is one-to-one if every single input gives a different output. This is, for all $x_1 ≠ x_2$ then $f(x_1) ≠ f(x_2)$


# Linear transformations
A function is $\color{#63acee}Linear$ if for every element $x ∈ 𝕏$, the function $f$ on $𝕏$ satisfies:
- $\color{#448AFF} f(x_i) + f(x_j) = f(x_i + x_j)$
- $\color{#3285e3} c·f(x) = f(c·x)$

# Function representation

[<img 
src="https://img.youtube.com/vi/q3zmcFvHxP4/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/q3zmcFvHxP4)

We can represent a function in many ways:
- Descriptively, using ordinary language and words.
- Algebraically, using symbols from algebra.
- Visually, using a function plot or graphics.
- Numerically, using tables of values.

To gain insight into the properties of the function we usually focus on some attributes:
- Zeros
  - Intersections with the axis are the zeros.
- Maximum/Minimum 
  - Points where the function reaches the highest value or lowest.
  - ___Relative___ maximum or minimum are highest or smallest points inside a small interval 
- Growth or decrease
  - Measured in a coefficient of difference: $\frac{f(a+h)-f(a)}{h} $



# Continuity 

[<img 
src="https://img.youtube.com/vi/BIQrnx-vvx8/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/BIQrnx-vvx8)

A function is continuous if, from any point of the function, you can find another point close to it, no matter how much you "zoom in". That is, no matter how close you look for a point, it exists inside a region centered in the chosen point.


# Inverse

[<img 
src="https://img.youtube.com/vi/9fJsrnE1go0/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/9fJsrnE1go0)

We say $g$ is the inverse of $f$ when these two relationships hold true for all possible $x$ and $y$:
- $g(f(x)) = x$
- $f(g(y)) = y$

If a function has an inverse then it is one-to-one and onto. A function that is one-to-one and onto has to have an inverse function.


# Increasing or Decrasing
A function is increasing in an interval 𝕀 if when $x_1 < x_2$ then $f(x_1) < f(x_2)$

A function is decreasing in an interval 𝕀 if when $x_1 < x_2$ then $f(x_1) > f(x_2)$

# Applications 

##  Distance


[<img 
src="https://img.youtube.com/vi/wzQstigxbuo/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/wzQstigxbuo)


## Production Costs
$Cost = Materials + HoursOfLavour$ 

## Areas of shapes
- Surface of a sphere: $S(r) = 4𝜋r²$


## Visible Distance
Given the curvature of earth, the maximum distance $D$ you can possibly see from a height $h$ is
$D(h) = \sqrt{2rh+h^2}$, with a radius of earth of $6,371 km$

## Size of pupils
The size of your pupil in millimeters is determined by using this formula, with $x$ in lumen 
```math
R(x) = \sqrt{\frac{13+7x^{0.4}}{1+4x^{0.4}}}
```

## Relativity
According to the Theory of Relativity, the length $L$ of a body is related to it's speed
```math
L(v) = 10 \sqrt{1-\frac{v^2}{c^2}}
```
where $c$ is the speed of light (300.000 ㎞:s)


## Taxes:
Taxes are calculated according to this formula in many countries
```math
T(x) = \left\{\begin{matrix}
0 & if  \;  x \in [0, 10.000] \\
0.08x &  if \; x \in (10.000, 20.000]  \\
1600 + 0.15x & if \; x > 20.000 
\end{matrix}\right.
```


# ⚠️ Equations are not functions
But all functions are equations.

An equation is a function if ___only one input can produce one output___.

This is, if one value of x can produce two different outputs it is not a function, but just an equation.

<img width="589" alt="Screenshot 2023-03-23 at 18 28 32" src="https://user-images.githubusercontent.com/25106693/227288361-9c87e7f4-f853-40fc-9ae4-7e268a4b619b.png">
