# Cota superior

Para un CONJUNTO S en el que para todo x de S x ≤ b, siendo b un punto de la recta, entonces:

`b=max S`

b es el máximo de S, si b∈S. Es decir, b es el punto de mayor valor del CONJUNTO S
```Ada
ℝ ─╊━━━━━━━━╉─
            b
```
Un conjunto puede no estar acotado superiormente.

Un conjunto con acotación abierta no tiene máximo. En estos  casos se sustituye por extremo superior. Se denomina como la acotación superior de menor valor para el CONJUNTO. En los conjuntos cerrados coincide con el máximo. Solo puede haber un solo extremo superior para un conjunto. 

También se denomina Supremo

`b=sup S`
```Ada
ℝ ─╊━━━━━━━━┽─
            b
```
El supremo o extremo superior puede **no** pertenecer al CONJUNTO, en caso de que pertenezca, existe máximo son iguales.

`max S = sup S`

# El axioma del Supremo
 (¿a que suena guay?)
Así en resumen, dice que todos los CONJUNTOS no vacíos (que contengan elementos) y que esté acotado superiormente tiene un punto que es supremo. (Si lo piensas, es obvio)

# Cota Inferior
Lo mismo pero al revés.

Análogamente en el extremo inferior de un CONJUNTO para el que todo x de S, x ≥ L, siendo L un punto de la recta, existe un mínimo. 

Si está acotado sin ser cerrado existe un extremo inferior, ínfimo. Si el ínfimo se da en un punto, entonces no hay una cota superior al punto en el CONJUNTO.

Se denominan

`min S`
`inf S`

si está acotado inferiormente el conjunto S cerrado entonces

`min S = inf S`
```Ada
ℝ ─╊━━━━━━━━┽─
   L 
min S        
```
```Ada
ℝ ─┾━━━━━━━━┽─
   L 
inf S        
```

Los CONJUNTOS tienen propiedades emergentes de estas definiciones. Por ejemplo

* Propiedad Aditiva
    - Dados dos subconjuntos no vacíos 𝖠 y 𝖡 de ℝ, sea el conjunto
        -  𝖢 = { 𝖺+𝖻 | 𝖺∈𝗔, 𝖻∈𝗕}
    - sup C = Sup A + Sup B
    - inf C = inf A + inf B

La demostración visual es compleja (pero más fácil que la matemática) y bastante más intuitiva. Siendo C  la definida arriba, el punto más pequeño de C será la suma de los dos puntos más pequeños de A y de B, y el más alto de C la suma de los dos más altos de A y B. (Las dos barras extra señalan la diferencia entre estos puntos para la suma geométrica)
```
𝔸 ─┾━━━━━━━━┽─
𝔹 ───┾━━━━┽─
      ➘       ➘
ℂ ────┾━━━━━━━━━━━━┽─
```

* Tma: Dados dos subconjuntos no vacíos 𝗔 y 𝗕 de ℝ tales que
    - 𝖺 ≤ 𝖻
* para todos 𝖺∈𝖠 y todo 𝖻∈𝖡 , entonces
    - ∃sup𝖠 ∃inf𝖡 : sup𝖠 ≤ inf𝖡

```
𝔸 ─┾━━━━━━━━┽────────
𝔹 ────────────┾━━━━┽─

```


# Principio de nueva Ordenación

_Todo conjunto no vacío de enteros positivos contiene uno que es el menor._

