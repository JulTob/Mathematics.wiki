# Matrix Algebra 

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
