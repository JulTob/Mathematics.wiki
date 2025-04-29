# Addition
For matrices to add they must be the same size.

In general for the addition $\color{#e2c163}A + B = C$ then
```math
\color{#e2c163}
c_{ij} = a_{ij} + b_{ij}
```

As an Example:
```math
\color{#ced36f}
\begin{pmatrix}
1 & 2 \\
3 & 4 \\
5 & 6 
\end{pmatrix}

+ 

\begin{pmatrix}
1 & 4 \\
2 & 5 \\
3 & 6 
\end{pmatrix} 


=


\begin{pmatrix}
1+1 & 2+4 \\
3+2 & 4+5 \\
5+3 & 6+6 
\end{pmatrix} 

=

\begin{pmatrix}
2 & 6 \\
5 & 9 \\
8 & 12 
\end{pmatrix} 
 

```

# Negation
In general for the negative of a Matrix $\color{#b6e387}￢A = C$ then
```math
\color{#b6e387}
c_{ij} = ￢a_{ij}
```

## Subtraction
In general for the subtraction $\color{#9af2a6} A-B = A + (￢B) = C$ then
```math
\color{#9af2a6}
c_{ij} = a_{ij} - b_{ij} = a_{ij} + ￢b_{ij}
```

As an Example:
```math
\color{#9af2a6}
\begin{pmatrix}
1 & 2 \\
3 & 4 \\
5 & 6 
\end{pmatrix}

- 

\begin{pmatrix}
1 & 4 \\
2 & 5 \\
3 & 6 
\end{pmatrix} 


=


\begin{pmatrix}
1-1 & 2-4 \\
3-2 & 4-5 \\
5-3 & 6-6 
\end{pmatrix} 

=

\begin{pmatrix}
0 & -2 \\
1 & -1 \\
2 & 0 
\end{pmatrix} 
 

```

# Scalar Multiplication
In general, for the scalar of a Matrix $A$ by a factor $k$ 
$\color{#7affcc}kA = C$ then
```math
\color{#7affcc}
c_{ij} = k·a_{ij}
```

As an Example:
```math
\color{#7affcc}
10·
\begin{pmatrix}
1 & 2 \\
3 & 4 \\
5 & 6 
\end{pmatrix}

=


\begin{pmatrix}
10·1 & 10·2 \\
10·3 & 10·4 \\
10·5 & 10·6 
\end{pmatrix} 

=

\begin{pmatrix}
10 & 20 \\
30 & 40 \\
50 & 60 
\end{pmatrix} 

 

```


# Matrix Multiplication
Let us be clear here. We made up these rules. Matrix multiplication could have worked in many different ways ( $c_{rc} = a_{rc}·b_{rc}$ is a good example, the Hadamard product) but we __choose__ these rules because they have a very _useful_ meaning. Applied to stuff that moves and stretches in any way this specific way performs a _transformation_. It describes these movements and it codifies useful information.



## Transformation application
```math
𝐂_{r⨯c} = 𝐀_{r⨯n}𝐁_{n⨯c}
```
```math
[c_{rc}]\sum_{i=1}^{n} a_{ri}·b_{ic}
```
```math
𝐀_{₁⨯₂} = 
\begin{bmatrix}
1 & 2
\end{bmatrix}
　　　
𝐁_{₂⨯₂} = 
\begin{bmatrix}
3 & 5 \\
7 & 11
\end{bmatrix}
　　　
𝐂_{₁⨯₂} = 𝐀_{₁⨯₂}·𝐁_{₂⨯₂} =
\begin{matrix}
  &   & 3         & 5 \\
  &   & 7         & 11 \\
1 & 2 & [1·3 + 2·7 & 5·1 + 11·2 ]
\end{matrix}
=
\begin{bmatrix}
17 & 27
\end{bmatrix}

```
## Hadamard Product
The product of  the elements at the same position.
$c_{rc} = a_{rc}·b_{rc}$
```math
𝐀_{₂⨯₂} = 
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
　　　
𝐁_{₂⨯₂} = 
\begin{bmatrix}
3 & 5 \\
7 & 9
\end{bmatrix}
　　
𝐂_{₂⨯₂} = 𝐀_{₂⨯₂}∙𝐁_{₂⨯₂} =
\begin{bmatrix}
1·3 & 2·5 \\
3·7 & 4·9
\end{bmatrix}
=
\begin{bmatrix}
3 & 10 \\
21 & 36
\end{bmatrix}
```

# Matrix Algebra and Abstraction: A Soft Introduction to Abstract Algebra 🧠📐✨

## Matrices as Algebraic Objects 🔲🔁

At first glance, matrices may seem like just tables of numbers. But in **matrix algebra**, they are much more—they behave as **algebraic structures** with specific rules for addition, scalar multiplication, and matrix multiplication. This structure reveals deeper patterns and sets the stage for abstraction.

## Matrix Operations 🔄

### Addition
Matrix addition is done by adding corresponding elements:

```math
(A + B)_{ij} = A_{ij} + B_{ij}
```

This operation is:
- **Commutative**: $A + B = B + A$
- **Associative**: $(A + B) + C = A + (B + C)$
- **Identity Exists**: The zero matrix $0$ satisfies $A + 0 = A$
- **Inverse Exists**: For every matrix $A$, there exists $-A$ such that $A + (-A) = 0$

### Scalar Multiplication
A matrix can be multiplied by a scalar $k \in \mathbb{R}$:

```math
(kA)_{ij} = k * A_{ij}
```

Scalar multiplication is:
- **Distributive** over matrix addition: $k(A + B) = kA + kB$
- **Distributive** over scalar addition: $(k + l)A = kA + lA$
- **Associative** for scalars: $k(lA) = (kl)A$
- **Identity Exists**: $1 * A = A$

### Matrix Multiplication
Matrix multiplication combines rows from the first matrix with columns of the second:

```math
C = AB \Rightarrow C_{ij} = \sum_k A_{ik} * B_{kj}
```

Matrix multiplication is:
- **Associative**: $(AB)C = A(BC)$
- **Left and Right Distributive**: $A(B + C) = AB + AC$ and $(A + B)C = AC + BC$
- **Not Commutative**: $AB \neq BA$ generally

It is defined **only when** the number of **columns in the first matrix** equals the number of **rows in the second**. For instance:

```math
A_{2x3} * B_{3x2} = C_{2x2}
```

Each element of $C$ is calculated by taking the dot product of a row from $A$ and a column from $B$.

> **Note**: Matrix multiplication is not just about numbers—it's about **transforming space**.

## Matrices as Linear Maps 🧭

Matrices can be seen as **functions**. An $m * n$ matrix $A$ maps:

```math
A : \mathbb{R}^n \to \mathbb{R}^m
```

So matrix multiplication is essentially **function composition**. Each matrix acts on vectors, transforming space by applying linear operations.

## From Matrix Algebra to Abstract Algebra 🌐

Matrix operations reveal deeper algebraic structure:

- **Abelian Group under Addition**: Matrices add associatively and commutatively, with identities and inverses.
- **Vector Space**: With scalar multiplication, matrices form a space over $\mathbb{R}$.
- **Ring**: With both addition and multiplication, matrices form a non-commutative ring with identity (for square matrices).

This bridges into **abstract algebra**:

- **Groups**: Invertible $n * n$ matrices form the **general linear group** $GL(n)$.
- **Modules**: Vector spaces generalized to arbitrary rings.

## Why This Matters 🌱

Matrix algebra is not just computational—it reflects the logic of structure. Each property (associativity, distributivity, identity) connects to broader abstract frameworks. Seeing matrices as **transformations**, **functions**, and **ring elements** brings you naturally into the language of algebraic abstraction.

## Summary 💡

Matrix algebra introduces the core algebraic ideas of identity, inverse, composition, and structure. These ideas prepare you for abstract algebra, where familiar operations on matrices become a model for much more general mathematical systems. Learning matrix operations is your first encounter with the machinery of abstraction.