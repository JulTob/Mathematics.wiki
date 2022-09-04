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
