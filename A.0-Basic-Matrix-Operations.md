# Introduction. 

A **matrix**  is a rectangular array of numbers arranged in rows and columns

Matrices are used to:
- organize data 
and 
- to represent linear transformations in mathematics. 

 This page introduces the **basic operations on matrices**: **addition**, **scalar multiplication**, **matrix multiplication**, and the **transpose**, as well as the special **identity** and **zero** matrices. Each operation is defined with an example, and we outline fundamental properties (like associativity and distributivity) that will be useful in more advanced topics.


## Matrix Addition

 Two matrices can be added **only if they have the same dimensions** (same number of rows and columns). The **sum** \$C = A + B\$ is obtained by adding corresponding entries of \$A\$ and \$B\$. In symbols, if \$A\$ and \$B\$ are both \$m\times n\$ matrices, then each entry of \$C\$ is \$C\_{ij} = A\_{ij} + B\_{ij}\$.

```Ada
if size(A) = size(B) then
 for all i,j
   C := A+B is
     C(i,j) = A(i,j) + B(i,j) 
```
```mermaid 
flowchart TD
    M1(A)
    M2(B)
     e1(("$$a_{ij}$$"))
     e2(("$$b_{ij}$$"))
     ef(("$$a_{ij} + b_{ij}$$"))
    Mf(A+B)
   M1 o-->|ij| e1
   M2 o-->|ij| e2 
   e1 --> ef
   e2 --> ef
   ef --o|ij| Mf
    
```

Let
 
$$
A = \begin{pmatrix}
2 & 0 & 5\\
1 & 6 & 8
\end{pmatrix}
$$

and 

$$
B = \begin{pmatrix}
3 & 5 & 7\\
1 & 0 & 2
\end{pmatrix}
$$

Both are $2\times 3$ matrices. Their sum is obtained by adding entries at the same position:


$$
A+B = \begin{pmatrix}
3+2 & 5+0 & 7+5\\ 
1+1 & 0+6 & 2+8 \\ 
\end{pmatrix} = \begin{pmatrix}
5 & 5 & 12\\ 
2 & 6 & 10 \\ 
\end{pmatrix}
$$

Each entry of \$A+B\$ is the sum of the corresponding entries from \$A\$ and \$B\$, as shown above.

**Properties of Addition:** Matrix addition shares similar properties with ordinary addition of numbers:

* ### **Commutative:** 
  - \$A + B = B + A\$.
* ### **Associative:** 
  - \$(A + B) + C = A + (B + C)\$.
* ### **Additive Identity:** 
  - There is a **zero matrix** \$0\$ (all entries 0) such that \$A + 0 = A\$. 
  - For example, the \$2\times3\$ zero matrix:

$$
0\_{2\times3} = \begin{pmatrix}
0&0&0 \\
0&0&0
\end{pmatrix}\
$$

* ### **Additive Inverse:** 
  - Every matrix \$A\$ has an inverse under addition, namely \$-A\$, such that \$A + (-A) = 0\$. (The matrix \$-A\$ is obtained by negating each entry of \$A\$.)

These properties mean that matrices (of the same size) form an **abelian group** under addition: you can reorder or regroup sums without changing the result, 0 acts like “zero,” and each matrix has an additive inverse.

## Scalar Multiplication

**Definition:** A matrix can be multiplied by a **scalar** (a single number). If \$k\$ is a scalar and \$A\$ is a matrix, the **scalar multiple** \$kA\$ is computed by multiplying *each entry* of \$A\$ by \$k\$: 

$$
kA_{ij} = k \cdot A_{ij}
$$

The result \$kA\$ has the same dimensions as \$A\$.

```Ada
C := α·A is
   for all i,j
     c(i,j) = α·A(i,j)
```

**Example (Scalar multiplication):** Let 

$$
A = \begin{pmatrix}2 & 0 & 5\\
1 & 6 & 8\end{pmatrix}\
$$

and let \$k = 3.5\$. Then

$$
kA = 3.5 \begin{pmatrix}
2 & 0 & 5\\
1 & 6 & 8
\end{pmatrix} =   
\begin{pmatrix}
3.5 \cdot 2 & 3.5 \cdot 0 & 3.5 \cdot 5\\
3.5 \cdot 1 & 3.5 \cdot 6 & 3.5 \cdot 8
\end{pmatrix} = 
\begin{pmatrix}
7 & 0 & 17.5\\
3.5 & 21 & 28
\end{pmatrix}
$$

as each entry of \$A\$ is multiplied by 3.5.

**Properties of Scalar Multiplication:** Multiplying matrices by scalars has properties analogous to real-number arithmetic:

* **Distributive (over matrix addition):** \$k(A + B) = kA + kB\$.
* **Distributive (over scalar addition):** \$(k + \ell),A = kA + \ell A\$, where \$k,\ell\$ are scalars.
* **Associative (with scalars):** \$k(\ell A) = (k,\ell),A\$. (First multiplying \$A\$ by \$\ell\$, then by \$k\$, is the same as multiplying by the product \$k\ell\$ in one step.)
* **Scalar Identity:** \$1 \cdot A = A\$. Multiplying by 1 leaves any matrix unchanged.

These ensure that scaling a matrix behaves consistently. For instance, \$2(A+B)\$ gives the same result as \$2A + 2B\$, and so on.

| Properties  | . |
| ----------- | - |
| Associative | $A+B+C = (A+B)+C = A+(B+C)$ |
| Commutative | $A+B = B+A$
| Neutral     | $A+𝟘 = A$
| Negative    | $A+A^{\neg} = 𝟘$ ⇔ $A^{\neg} = -1·A$
| Scalar-Distributive | $α·(A+B)= α·A + α·B$ 
| Matrix-Distributive | $(α+β)·A= α·A + β·A$
| Scalar-Asociative | $α·β·A= (α·β)A= α·(β·A)$
| Scalar Unit | $1·A = A$

## Matrix Multiplication

The **product** of two matrices \$A\$ and \$B\$ is defined only when the number of columns of \$A\$ equals the number of rows of \$B\$. If \$A\$ is an \$m \times r\$ matrix and \$B\$ is an \$r \times n\$ matrix, then their product \$AB\$ is an \$m \times n\$ matrix. (If the inner dimensions do not match, the product \$AB\$ is *not defined*.) Each entry of \$AB\$ is computed as a **dot product** of a row of \$A\$ with a column of \$B\$: for the entry in the \$i\$-th row and \$j\$-th column,

```Ada
C := A·B is
   for all i,j
     c(i,j) = ∑ₙ A(i,n)·B(n,j)
```

$$
AB_{ij} = \sum_{k=1}^{r} A_{ik} B_{kj}
$$

summing over the \$r\$ terms where the indices overlap. In other words, to get \$(AB)\_{ij}\$, take the \$i\$-th row of \$A\$ and the \$j\$-th column of \$B\$, multiply them element-wise and add the results.

Visualization of matrix multiplication: the number of columns of the first matrix equals the number of rows of the second. In this example, a \$4\times 3\$ matrix multiplies a \$3\times 4\$ matrix, producing a \$4\times 4\$ result. Each entry of the product is computed by taking a row from the first matrix and a column from the second and calculating their dot product.

**Example (Matrix multiplication):** Let

$$
A = \begin{pmatrix}
1 & 2 & 3\\
4 & 5 & 6
\end{pmatrix}·
B = \begin{pmatrix}
1 & 2\\
3 & 4\\
5 & 6
\end{pmatrix}. 
$$

Matrix \$A\$ is \$2\times 3\$ and \$B\$ is \$3\times 2\$, so the product \$AB\$ is defined (the inner dimensions 3 match) and will be a \$2\times 2\$ matrix. We compute each entry of \$C = AB\$:

* $C\_{11}$ is the dot product of the 1st row of \$A\$ and 1st column of \$B\$: \$(1,2,3)\cdot(1,3,5) = 1\cdot 1 + 2\cdot 3 + 3\cdot 5 = 22\$.
* \$C\_{12}\$ is the 1st row of \$A\$ with 2nd column of \$B\$: \$(1,2,3)\cdot(2,4,6) = 1\cdot 2 + 2\cdot 4 + 3\cdot 6 = 28\$.
* \$C\_{21}\$ is the 2nd row of \$A\$ with 1st column of \$B\$: \$(4,5,6)\cdot(1,3,5) = 4 + 15 + 30 = 49\$.
* \$C\_{22}\$ is the 2nd row of \$A\$ with 2nd column of \$B\$: \$(4,5,6)\cdot(2,4,6) = 8 + 20 + 36 = 64\$.

Thus,

$$
AB = C = \begin{pmatrix}
22 & 28\\
49 & 64
\end{pmatrix}. 
$$


> Matrix multiplication is easier to work out with a systematic procedure, but this example shows how each entry is formed by multiplying and adding along a row and a column.

**Properties of Matrix Multiplication:** Matrix multiplication behaves differently from addition. Some key properties:

* **Associative:** 
  - \$(AB)C = A(BC)\$, whenever the products are defined. (You can group multiplications without ambiguity.)
* **Distributive:** 
  - \$A(B + C) = AB + AC\$ and \$(A + B)C = AC + BC\$, whenever those sums and products are defined. Matrix multiplication distributes over matrix addition from both the left and right sides.
* ****Not Commutative:**** 
  - In general, \$AB \neq BA\$. Even when both \$AB\$ and \$BA\$ are defined, their results can be different or one may not even be defined if dimensions don’t allow the swap. (Only in special cases do matrices commute under multiplication.)
* **Identity Element:** 
  - For square matrices, the **identity matrix** \$I\$ (see below) acts as a multiplicative identity: \$AI = IA = A\$ for any matrix \$A\$ of the same size. There is an identity matrix of size \$n\$ for each \$n\$, usually denoted \$I\_n\$.

1. Associativ
   - `ABC = (AB)C = A(BC)`
2. Elemento Neutro Diestro
   - `A·I = A`
3. Elemento Neutro Siniestro
   - `I·A = A`
4. Asociativa respecto al producto escalar
   - `𝛼(AB) = (𝛼A)B = A(𝛼B)`
5. Distributiva respecto a la suma por la diestra
   - `A(B+C) = AB + AC`
6. Distributiva respecto a la suma por la siniestra
   - `(B+C)A = BA + CA`



# Transpuesta

## Propiedades
1. `(A+B)ᵀ=Aᵀ+Bᵀ`
2. (∑Aₙ)ᵀ = ∑ Aₙᵀ
3. (αA)ᵀ=αAᵀ
4. (A·B)ᵀ=Bᵀ·Aᵀ
5. (∏₁ⁱ Aₙ )ᵀ = ∏ᵢ¹ Aₙᵀ  

# En Matrices Cuadradas
1. A+Aᵀ es simétrica
2. A-Aᵀ es antisimétrica
3. A se puede escribir como la suma de una matriz simétrica y una asntisimétrica 
4 A·Aᵀ es simétrica


# Traza
1. tr(A+B) = tr(A) + tr(B)
2. tr(αA) = α·tr(A)
3. tr(A) = tr(Aᵀ)
4. tr(AB) = tr(BA)