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


# Matrices & Determinants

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

# Determinante
En una matriz $2×2$ tal que : 
```math
\color{Silver}
𝗔 = \begin{bmatrix}
a & b \\
c & d 
\end{bmatrix}
```
La fórmula ${\color{Gold}ad-bc}$ es el ${\color{Gold}Determinante}$.

Por Tanto $𝗔^{-1}$ existe si ${\color{Gold} Det(𝗔)} ≠ 0$

𝗔 y 𝗕 son Matrices equivalentes (Describen el mismo sistema de ecuaciones) sii son del mismo tamaño $n×n$ y $Det(𝗔)=Det(𝗕)$


# Regla de Cramer
Para el sistema lineal
```math
\left\{\begin{matrix}
ax + by = {\color{Red} r} \\
cx + dy = {\color{Red} s} 
\end{matrix}\right.
```
se tiene la solución 
```math
x = 
\frac{
 \begin{vmatrix}
 {\color{Red} r} & b \\
 {\color{Red} s} & d
 \end{vmatrix}
}{
 \begin{vmatrix}
 a & b \\
 c & d
 \end{vmatrix}
}
⠀⠀⠀⠀⠀⠀⠀⠀
y = 
\frac{
 \begin{vmatrix}
 a & {\color{Red} r}  \\
 c & {\color{Red} s}
 \end{vmatrix}
}{
 \begin{vmatrix}
 a & b \\
 c & d
 \end{vmatrix}
}
```
Siempre que el determinante de la matriz del sistema sea diferente a cero