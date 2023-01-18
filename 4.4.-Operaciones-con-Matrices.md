# Suma 
```Ada
if size(A) = size(B) then
 C := A+B is
   c(i,j) = A(i,j) + B(i,j)
   for all i,j
```

# Producto Escalar
```Ada
C := α·A is
   c(i,j) = α·A(i,j)
   for all i,j
```

## Propiedades
1. Asociativa
   - `A+B+C = (A+B)+C = A+(B+C)`
2. Conmutativa
   - `A+B = B+A`
3. Neutro
   - `A+𝟘 = A`
4. Opuesto
   - `A+A̚ = 𝟘`
   - `A̚ = -1·A`
5. Distributiva a la suma de matrices
   - `α·(A+B)= α·A + α·B`
6. Distributiva a la suma de escalares
   - `(α+β)·A= α·A + β·A`
7. Asociativa respecto del producto de escalares
   - `α·β·A= (α·β)A= α·(β·A)`
8. Unidad escalar
   - `1·A = A`

# Producto de Matrices
```Ada
C := A·B is
   c(i,j) = ∑ₙ A(i,n)·B(n,j)
   for all i,j
```

## Propiedades
1. Asociativa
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