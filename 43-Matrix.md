# Matrices

A matrix is a rectangular array of elements arranged in horizontal rows and vertical columns, and usually enclosed in brackets.

Matrices are designated by boldface uppercase letters. 

A general matrix __𝑨__ having _r_ rows and _c_ columns may be written

```math
\color{Aqua}
𝑨=
\begin{bmatrix}
a_{11} & a_{12} & ... & a_{1c} \\
a_{21} & a_{22} & ... & a_{2c} \\
... & ... & ⋱ & ︙ \\
a_{r1} & a_{r2} & ... & a_{rc} 
\end{bmatrix}
```

A matrix having $r$ rows and $c$ columns has _order_ (or size) " $r$ by $c$." usually written $r×c$.

We can refer to a matrix at any general element $a_{ij}$ as $[a_{ij}]$

## Square Matrix
A Matrix is a _square Matrix_ if it has the same number of rows and columns.

$r×c$ = $s×s$

Is usually denoted by a single subscript for size

$𝑨_s$

# Transpose 
 The transpose __𝑨ᵀ__ of a Matrix 𝑨 is obtained by switching the element in (row $i$, column $j$) for the element in (row $j$, column $i$).

```math
\color{#8ab4ff}
𝑨ᵀ=
\begin{bmatrix}
a_{11} & a_{21} & ... & a_{r1} \\
a_{12} & a_{22} & ... & a_{r2} \\
... & ... & ⋱ & ︙ \\
a_{1c} & a_{2c} & ... & a_{cr} 
\end{bmatrix}
```

$[a_{ij}]ᵀ = [a_{ji}]$

```math
\color{#00cdff}
𝑩 =
\begin{bmatrix}
1 & 2 & 3 & 4 \\
5 & 6 & 7 & 8 
\end{bmatrix}
　　　
𝑩ᵀ =
\begin{bmatrix}
1 & 5 \\
2 & 6 \\
3 & 7 \\
4 & 8 
\end{bmatrix}
```




# SPECIAL MATRICES

# The Zero Matrix
for all r,c $[a_{rc}] = 0$
```math
\color{#00e0ff}
𝐙_{₂⨯₂} = 
\begin{bmatrix}
0 & 0 \\
0 & 0 
\end{bmatrix}
```



# Symmetric Matrices
for all r, c $[a_{rc}] = [a_{cr}]$
```math
\color{#00f8ec}
S_{₂⨯₂} = 
\begin{bmatrix}
1                & {\color{yellow}2}  & {\color{gold}3} \\ 
{\color{yellow}2} & 4                 & {\color{orange}5} \\
{\color{gold}3}  & {\color{orange}5} & 6 
\end{bmatrix}
```


# Triangular Matrices
Triangular Matrices are square matrices in which the elements above (or below) the diagonal are all equal to zero.

Upper: For c<r $a_{rc} = 0$
```math
\color{#ff73de}
\begin{bmatrix}
1 & 2 & 3 \\ 
{\color{red}0} & 4 & 5 \\
{\color{red}0} & {\color{red}0} & 6 
\end{bmatrix}
```


Lower: For c>r $a_{rc} = 0$
```math
\color{#d295ff}
\begin{bmatrix}
1 & {\color{red}0} & {\color{red}0} \\ 
2 & 4 & {\color{red}0} \\
3 & 5 & 6 
\end{bmatrix}
```

# Diagonal Matrix

Is a square matrix in wich all elements that are not part of its diagonal are equal to zero.

For $c≠r ⟹ a_{cr}=0$

Example:
```math
\color{#7affcc}
\begin{bmatrix}
1 & {\color{red}0} & {\color{red}0} \\ 
{\color{red}0} & 4 & {\color{red}0} \\
{\color{red}0} & {\color{red}0} & 6 
\end{bmatrix}
```

### Powers of Diagonal Matrices
For all diagonal matrices we have that
```math
\color{#a3f09e}
\begin{bmatrix}
a_{11} & 0 & … & 0 \\ 
0 & a_{22} & … & 0 \\
… & … & ⋱ & ︙ \\
0 & 0 & … & a_{nn}
\end{bmatrix} ^p
= 
\begin{bmatrix}
a_{11}^p & 0 & … & 0 \\ 
0 & a_{22}^p & … & 0 \\
… & … & ⋱ & ︙ \\
0 & 0 & … & a_{nn}^p
\end{bmatrix}
```


# The Identity Matrix
for r=c $[a_{rc}] = 1$, else $[a_{rc}] = 0$,
```math
\color{#00eeff}
𝐈_{₂⨯₂} = 
\begin{bmatrix}
1 & 0 \\
0 & 1 
\end{bmatrix}
```

- For all $A_n · I_n = A_n$
- For all $I_n · A_n = A_n$
- $𝐈_{r} · A_{r⨯c} = A_{r⨯c}$
- $A_{r⨯c} · 𝐈_{c} = A_{r⨯c}$

# [Inverse Matrices](https://github.com/JulTob/Mathematics/wiki/0.M.I--Inverse-Matrices#inverse-matrices)
If two square matrices, $A_n$ and $B_n$, are such as
```math
\color{#c7de7a}
A_n·B_n = I_n
```


# Matrices 

The array of `m×n` (real) numbers `𝒂ᵢⱼ` consisting of m rows and n columns 
```Ada
𝐀 = 
⎛ 𝒂₁₁	𝒂₁₂	…	𝒂₁𝚗	⎞
⎢ 𝒂₂₁	𝒂₂₂ 	… 	𝒂₂𝚗	⎥
⎢ … 	… 	⋱	  …	⎥
⎝ 𝒂𝚖₁ 	𝒂𝚖₂ 	⋯ 	𝒂𝚖𝚗	⎠
```
is called an `m×n` matrix with the numbers `𝒂ᵢⱼ` as its elements. 

The following notation will be used for a matrix:
```Ada
The Matrix:
 𝐀⃣ 
The element:
𝐀(i,j) {i = 1, 2, ⋯ , m; j = 1, 2, ⋯ , n}
𝒂ᵢⱼ
```
where subscripts i and j denote the rows and columns position, respectively. 







# Espacio de Matrices
$𝔐_{m⨯n} (𝕂)$ es el conjunto de matrices de tamaño $m⨯n$ cuyas entradas son elements de $𝕂$

The set of all matrices of size `m×n` with elements from the set $𝕂$ is denoted by:

```Ada
𝕄ₘₓₙ(𝕂)
```








# Matriz Cuadrada
Una matrix con $m=n$


















# Traza de la Matriz
Es la suma de los elements de su diagonal
`tr( A⃣ ) = ∑A(i,i)`



# Transpose
By interchanging a matrix's rows and columns, we get the transpose of the matrix denoted by Aᵀ. Thus we write Aᵀ(i,j) = A(j,i). 

# Matriz simétrica
si `A=Aᵀ`

# Matriz Antisimétrica
si `-A=Aᵀ`


# Matriz Transpuesta Conjugada
`Aᵀᶜ : Aᵀᶜ(i,j) = complejoConjugado(A(j,i))`
 
# Matriz Hermítica
Matriz Cuadrada.   
`A(i,j) = Aᵀᶜ`



# Matric triangular superior
`si A(i<j,j)=0`

# Matric triangular inferior
`si A(i>j,j)=0`


# Matriz Diagonal 
`si A(i≠j,j)=0`
```Ada
⎛　𝒂₁₁	0	0  　⎞
⎢　0	𝒂₂₂ 	0 　 ⎥
⎝　0 	0 	𝒂₃₃　⎠
```

# Matriz Identidad
`A⃣ · I⃣ = A⃣ `
`si A(i=j,j):= 1; else :=0`
```Ada
⎛　1	0　　　0　⎞
⎢　0	1　　　0　⎥
⎝　0 	0　　　1　⎠
```


# Matriz Nula 
`A⃣ = 0⃣ `
`si A(i,j) :=0`
```Ada
⎛　0	0　　　0　⎞
⎢　0	0　　　0　⎥
⎝　0 	0　　　0　⎠
```
## Matriz Nula de Orden n
Ceros en la diagonal principal.

## Fila / Columna nula
Si todas las entradas de la Fila/Columna son $0$


# Submatriz
La matriz obtenida a partir de la eliminación de filas o columnas de otra matriz raiz.


# Inversa de una Matriz
Sea 𝗔 una matriz cuadrada $n×n$. Si existe una matriz $𝗔^{-1}$ tal que 
```math
\color{Silver}
𝗔 𝗔^{-1} = 𝗜_n
```
Entonces decimos que $𝗔^{-1}$ es la Matriz Inversa de $𝗔$


Para una matriz $2×2$ tenemos que para
```math
\color{Silver}
𝗔 = \begin{bmatrix}
a & b \\
c & d 
\end{bmatrix}
```
entonces
```math
\color{Silver}
𝗔^{-1} = \frac{1}{\color{Gold}ad-bc} 
\begin{bmatrix}
d & -b \\
-c & a 
\end{bmatrix}
```
Si ${\color{Gold}ad-bc} = 0$, entonces 𝗔 no tiene inversas.



# Matrix Algebra 
Ante el sistema:
```Py
	a11 x + a12 y + a13 z + a14 t = C1
	a21 x + a22 y + a23 z + a24 t = C2
	a31 x + a32 y + a33 z + a34 t = C3
	a41 x + a42 y + a43 z + a44 t = C4
```
Se puede expresar en forma de Matriz
```Ada

(A) = 	⎛	a11	a12	a13	a14	⎞
	⎜	a21	a22	a23	a24	⎟  
	⎜	a31	a32	a33	a34	⎟
	⎝	a41	a42	a43	a44	⎠
```

# Rango de una matriz
Número de filas y columnas de una matriz, si es cuadrada ha de ser único, mismo nº de filas y de columnas.

```math
ran(A) = 4 ó 2x2
```

	Se pueden calcular las incógnitas de una matriz sustituyendo la columna propia (es decir, la parte de la matriz que corresponde a los valores de la incógnita) por los resultados de las determinaciones, dividiendo la matriz resultante entre la matriz inicial.

```Ada
x =	|	C1	a12	a13	a14	|
	|	C2	a22	a23	a24	|
	|	C3	a32	a33	a34	|
	|	C4	a42	a43	a44	|  
      ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
		|A|

```

	Para diferenciar si una matriz representa un sistema compatible debemos observar si al tomarla con los resultados (Cn) mantiene el mismo rango. Para esto debemos calcular el determinante de ambas, equivalente al rango.

El determinante de una matriz se calcula en estrella:
Se suman los que tengan dirección \ y se restan los de /

Si el determinante es igual a cero la inversa no existe (A^-1)

También se puede sacar el determinante por partes, si se trata de una matriz triangular.
en este caso el determinante de a11 se multiplicaría por el determinante de la matriz marcada en magenta, pudiendo ser cualquiera de los dos casos de ser a12 y a13 valor de 0 ó a21 a31 a41 valor 0. Esto se puede obtener por varias transformaciones de Gauss, pero hay que tener en cuenta las transformaciones (las independientes de las filas, el cambio de posición entonces se multiplica por (-1)).


# Operaciones con matrices

Para sumar matrices se suma el a11 con el b11 en la posición 11, y lo mismo con todos en las posiciones ixj.

Además:
(A+B)+C=A+(B+C)    
A+B=B+A    

Para Multiplicar Matrices tienen que tener la primera el mismo número de filas que la segunda columnas, de la misma longitud. De esta dimensión será la matriz resultante.
```Ada
AxB  >>  |2x3| x |3x2|=|2x2|     

| a11 a12 a13|	| b11  b12 |         
| a21 a22 a23| x| b21  b22 |  =   
		| b31  b32 |                    

| (a11xb11+a12xb21+a13xb31)11    (a11xb12+a12xb22+a13xb32)12 |
| (a21xb11+a22xb21+a23xb31)21    (a21xb12+a22xb22+a23xb32)22 |	

```
Importante: AxB=/=BxA, en este caso está indeterminada.


# Sistemas de ecuaciones con incógnitas
```Ada
╭	a11	a12	a13	a14	┊C1 ╮
│	a21	a22	a23	a24	┊C2 │
│	a31	a32	a33	a34	┊C3 │
╰	a41	a42	a43	a44	┊C4 ╯	
```

### Tipos
* Incompatible: No tiene solución

* Compatible: Tiene solución.
    - Determinadas: Si tiene una solución
    - Indeterminadas: Si tiene infinitas soluciones.
      		




# Resolución por Gauss.
Se hace uso de la matriz unidad o Identidad
```Ada
|	1	0	0	0|
|	0	1	0	0|  Identidad de orden 4
|	0	0	1	0|
|	0	0	0	1|
```
Hay que transformar, mediante métodos elementales de matrices, la matriz A y la Identidad simultáneamente






## Matrices: 
Linear relations between variables.
```
𝗔₃༝₂=
┌───┬────┐
┃𝖺₁₁ ┊ 𝖺₁₂│
├───┼────┤
┃𝖺₂₁┊ 𝖺₂₂│
├───┼────┤
┃𝖺₃₁┊ 𝖺₃₂│
└───┴───━┛

𝗔 𝙵𝚒𝚕𝚊𝚜ᳵ𝙲𝚘𝚕𝚞𝚖𝚗𝚊𝚜

𝗔₃༝₂ ∙𝗕₂༝₂=
          ┌─────────────────┬────┐
          ┃𝗯₁₁              ┊ 𝗯₁₂│
          ├─────────────────┼────┤
          ┃𝗯₂₁              ┊ 𝗯₂₂│
          └─────────────────┴───━┛
┌───┬────┐╔══════════════════╦═╗
┃𝖺₁₁┊ 𝖺₁₂│║ 𝖺₁₁ 𝗯₁₁ + 𝖺₁₂ 𝗯₂₁║. ║
├───┼────┤╠══════════════════╬═╣
┃𝖺₂₁┊ 𝖺₂₂│║                  ║ ║
├───┼────┤╠══════════════════╬═╣
┃𝖺₃₁┊ 𝖺₃₂│║.                 ║.║
└───┴───━┛╚══════════════════╩═╝

c𝑓ᳵ𝑐=𝖺(fila)•𝖻(columna)
    Producto vector punto de la fila de 𝗔 con la columna de 𝖡

```


# DETERMINANTES

Hay ciertos indicios de la teoría de los determinantes en los trabajos
de Leibniz, Cramer y Lagrange, se progresa en ella con Laplace
y Vandermonde (siglo XVIII), y se desarrolla por completo con Cauchy
(siglo XIX).

Al igual que otras ramas de las matemáticas, Cauchy trató esta teoría de
forma sistemática, rigurosa y elegante. La hizo pública en una memoria
que expuso en 1812. A partir de entonces utilizó los determinantes en
multitud de ocasiones: aplicados a la propagación de ondas, a proble-
mas geométricos, físicos, etc.

```Ada
Det(
╭   ╮
│a b│ 
│c d│
╰   ╯
) = a·d - b·c


Det(
╭            ╮
│a₁₁ a₁₂ a₁₃ │ 
│a₂₁ a₂₂ a₂₃ │
│a₃₁ a₃₂ a₃₃ │
╰            ╯
) = 
a₁₁ Det( 
   ╭         ╮
   │ a₂₂ a₂₃ │
   │ a₃₂ a₃₃ │
   ╰         ╯ )
− a₂₁ Det(  
   ╭         ╮
   │ a₁₂ a₁₃ │
   │ a₃₂ a₃₃ │
   ╰         ╯)
+ a₃₁ Det(  
   ╭         ╮
   │ a₁₂ a₁₃ │
   │ a₂₂ a₂₃ │
   ╰         ╯)


En General:
\\\  - ///

╭       ╮
│+ - + ⋯│ 
│- + - ⋯│
│+ - + ⋯│
│⋮ ⋮  ⋮ ⋯│
╰       ╯
```

Observa que, en los sistemas que tienen solución
única, el determinante de la matriz de los coeficientes
 es distinto de cero. Y en los restantes sistemas,
que son incompatibles o indeterminados, el determinante
 de la matriz de los coeficientes es cero.
De modo que los determinantes deter minan que
el sistema correspondiente tenga solución única o
no. De ahí su gran importancia.


1. El determinante de una matriz coincide con el de su traspuesta.
2. Si un determinante tiene una línea (fila o columna) de ceros, entonces su determinante es cero.
3. Si permutamos las dos filas (o las dos columnas) de una matriz, su determinante cambia de signo.
4. Si una matriz 2 × 2 tiene las dos filas (o las dos columnas) iguales, su determinante es cero.
5. Si multiplicamos cada elemento de una fila (o de una columna) de una matriz por un número, el determinante de esa matriz queda multiplicado por ese número.
6. Si una matriz tiene sus dos filas (o sus dos columnas) proporcionales, su determinante es cero.
7. Si una columna (o una fila) de una matriz es suma de dos, su determinate puede descomponerse en suma de los determinantes de dos matrices, del siguiente modo:

```Ada      
│a+a' b│ 
│c+c' d│
=
│a b│   │a' b│
│c d│ + │c' d│
``` 

8. Si a una columna (o a una fila) de una matriz se le suma la otra columna (o la otra fila) multiplicada por un número, el determinante de la nueva matriz es igual al de la primera.


9. El determinante del producto de dos matrices es igual al producto de sus determinantes: lA • BI = |Al • IBI


```Ada      
│ka kb│ 
│c   d│
=
k·
│a b│
│c d│ 


|A| = 1/|A|


|I| = 1
```

1. El determinante de una matriz es igual que el de su traspuesta:
`|A| = |A𝗍|`

2. Si una matriz cuadrada tiene una línea (fila o columna) de ceros,
su determinante es cero.

3. Si se permutan dos líneas paralelas de una matriz cuadrada, su de-
terminate cambia de signo.

4. Si una matriz cuadrada tiene dos líneas paralelas iguales, su deter-
minante es cero.

5. Si multiplicamos por el mismo número todos los elementos de
una línea (fila o columna) de una matriz cuadrada, su determinan-
te queda multiplicado por ese número.

6. Si una matriz cuadrada tiene dos filas (o dos columnas) proporcio-
nales, su determinante es cero


8. Si a una línea de una matriz le sumamos una combinación lineal
de las demás paralelas, su determinate no varía.

9. Si una matriz tiene una línea que es combinación lineal de las demás
paralelas, entonces su determinante es cero. Y, recíprocamente: si un
determinante es cero, tiene una fila (y una columna) combinación li-
neal de las demás.

El determinante del producto de dos matrices es igual al produc-
to de sus determinantes: `|A • B|= |A|·|B|`





# **Matrices**: The Puzzle Pieces of Linear Algebra 🧩  


## **The System of Equations**  

Consider this system of linear equations (cue the dramatic music 🎶):
```math
a_{11}x + a_{12}y + a_{13}z + a_{14}t = C_1  
```
```math
a_{21}x + a_{22}y + a_{23}z + a_{24}t = C_2  
```
```math
a_{31}x + a_{32}y + a_{33}z + a_{34}t = C_3  
```
```math
a_{41}x + a_{42}y + a_{43}z + a_{44}t = C_4
```

### **Matrix Representation** 💡
We can express this whole system in matrix form to make life easier (and cooler):
```math
|A| = 
\begin{pmatrix}
a_{11} & a_{12} & a_{13} & a_{14} \\
a_{21} & a_{22} & a_{23} & a_{24} \\
a_{31} & a_{32} & a_{33} & a_{34} \\
a_{41} & a_{42} & a_{43} & a_{44}
\end{pmatrix}
```
As long as the determinant of $|A|$ isn’t zero, this system has a unique solution. 💡

---

## **What is a Determinant?**  

The **determinant** is like the key to unlock the matrix. It tells us whether the matrix can be inverted (i.e., if it has a unique solution). If the determinant is zero, you're stuck with either **no solution** or **infinite solutions**. Not fun.

The **rank** of a matrix is the number of independent rows and columns. If it’s square, it’s like the matrix saying, “Yeah, I’ve got it all figured out.”

For example, if the matrix is 4x4 (like the one above), the rank should be 4, or sometimes lower like 2x2 in simpler cases.

---

## **Solving for Variables** 🕵️‍♂️

To solve for variables like $x$, we substitute the relevant column with the constants ($C_1, C_2, C_3, C_4$) and compute the determinant. For example:

To solve for $x$:
```math
x = \frac{
\begin{vmatrix}
C_1 & a_{12} & a_{13} & a_{14} \\
C_2 & a_{22} & a_{23} & a_{24} \\
C_3 & a_{32} & a_{33} & a_{34} \\
C_4 & a_{42} & a_{43} & a_{44}
\end{vmatrix}
}{
|A|
}
```

> **Pro Tip**: If the determinants match (i.e., the determinant of the matrix with $C$'s is equal to the original matrix), the system is **compatible** and has solutions.

---

## **Calculating Determinants**: The Star Method ✨  

You can calculate determinants like connecting dots in a star!  
- First, sum up the products of elements in the direction of $\backslash$.
- Then, subtract the products in the opposite direction, $\slash$. 

### **Determinant = 0?**
If the determinant is zero, the matrix can’t be inverted, meaning no unique solution exists.

---

## **Triangular Matrices** 🎲

If you’ve got a **triangular matrix**, it’s even easier! You just multiply the diagonal elements. No need to fuss around with the whole matrix. This method also works when applying **Gauss transformations**, where we juggle rows around, remembering that swapping rows multiplies the determinant by $(-1)$.

---

## **Matrix Operations** 🔄  

### **Addition**
Matrix addition is just adding the corresponding elements:
```math
(A+B)+C = A+(B+C)
```
Matrices are flexible like that. And the order doesn’t matter:
```math
A+B = B+A
```

### **Multiplication**
Multiplying matrices is a little trickier—it's not always possible! The number of **columns in the first matrix** must match the **number of rows in the second matrix**.

For example:
```math
A_{2x3} \cdot B_{3x2} = C_{2x2}
```

- Each element in the product matrix $C$ is the sum of products of elements from the corresponding row of $A$ and the column of $B$.

> **Note**: Matrix multiplication is not commutative:
```math
A \cdot B \neq B \cdot A
```
Sometimes, the multiplication order even leads to an indeterminate result!

---

## **Types of Systems** 🎯  

Once you’ve set up your matrix, you might encounter three different types of systems:

- **Incompatible**: No solution exists.
- **Compatible**: A solution exists:
  - **Determinate**: One unique solution.
  - **Indeterminate**: Infinite solutions (so many possibilities!)

---

## **Gaussian Elimination** 🎩  

Gaussian elimination uses **elementary row operations** to simplify the matrix into a form where the solution becomes clear. We transform the matrix into something resembling the **identity matrix** (like a secret agent disguise):
```math
\begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix}
```

By performing the same operations on both the original matrix and the identity matrix, we can solve for the unknowns.
