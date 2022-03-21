# Función escalonada.
Se llaman así a las funciones definidas "a trozos", es decir: tienen un valor constante a intervalos, siendo el valor de F(x) constante para todos los valores de x del intervalo.⁤⁤⁤⁫

```
│   ┄┄┄┄┄┄
│         ┄┄┄┄
│┄┄┄
┼───────────────
```

# Integrar funciones escalonadas.

Integrar significa obtener el área de la gráfica en cuestión.

Cuando queremos obtener un área tenemos que definir los puntos de inicio y cierre del intervalo a integrar, a y b, estos deben tomarse cerrados. La función debe de estar definida en todos los puntos del intervalo.
En las funciones escalonadas, se define una integral como.
```Ada
⌠b           n
⎮  𝑠(𝑥) 𝖽𝑥 = ∑ 𝑠ₖ·（𝑥ₖ-𝑥ₖ₋₁）
⌡a           k=1
```

que quiere decir que para las funciones escalonadas (scaled) la integral es igual a la suma de los productos de: el valor de s por el intervalo en el que mantiene ese valor, mientras     a < x < b .

```
│   ⣶⣶⣶⣶⣶⣶
│   ⣿⣿⣿⣿⣿⣿⣶⣶┄┄
│┄⣶⣶⣿⣿⣿⣿⣿⣿⣿⣿
┼───────────────
```
