# Optimización

# Teoría de Juegos

## Árboles de Juego

Representan las decisiones y sus posibles consecuencias.

## Conjuntos de Información: 

Indican qué información tienen los jugadores en cada punto del juego.

## Estrategias: 
Planes de acción que define cada jugador.

### _Ejercicio_
Imagina un juego simple entre dos jugadores, Ana y Bob, que se turnan para elegir entre dos opciones: A o B. El juego se desarrolla en dos etapas:

- En la primera etapa, Ana elige entre A o B sin que Bob lo sepa.
- En la segunda etapa, Bob elige, sabiendo lo que Ana eligió.

Los pagos dependen de las combinaciones de elecciones. Aquí hay un ejemplo de matriz de pagos:

Ana \ Bob | A | B
----------|---|----
A | 2,1 | 0,3
B | 3,0 | 1,2

1. _Dibuja el Árbol de Juego_
```mermaid
graph TD
    A[Ana] -->|A| B[Bob]
    A -->|B| C[Bob]
    B -->|A| BA((2,1))
    B -->|B| BB((3,0))
    C -->|A| CA((0,3))
    C -->|B| CB((1,2))

    style BA fill:#44f,stroke:#333,stroke-width:2px
    style BB fill:#44f,stroke:#333,stroke-width:2px
    style CA fill:#44f,stroke:#333,stroke-width:2px
    style CB fill:#44f,stroke:#333,stroke-width:2px

```

2. _¿Cuál sería una estrategia óptima para Ana y para Bob?_
> La estrategia óptima para un jugador depende de lo que espera que el otro jugador haga. Vamos a desglosar esto usando el concepto de estrategia dominante.
> ### Para Ana:

>    - Si Ana cree que Bob elegirá A, entonces su mejor respuesta es elegir B (ya que 3 > 2).
>    - Si Ana cree que Bob elegirá B, entonces también le conviene elegir B (ya que 1 > 0).

> Así que, independientemente de lo que Ana piense que hará Bob, le conviene más elegir B. Por lo tanto, elegir B es una estrategia dominante para Ana.
> ### Para Bob:

>    - Si Ana elige A, a Bob le conviene más elegir B (ya que 3 > 1).
>    - Si Ana elige B, a Bob también le conviene más elegir B (ya que 2 > 0).

> Entonces, independientemente de lo que elija Ana, a Bob le conviene más elegir B. Por lo tanto, elegir B es una estrategia dominante para Bob.

> ### Conclusión:

> La estrategia óptima para ambos jugadores en este juego es elegir siempre B. 👍

> Esto nos muestra un aspecto fascinante de la teoría de juegos: a veces, la mejor estrategia no depende de lo que el otro jugador haga, sino de maximizar nuestro propio resultado en todas las situaciones posibles.


3. _Si Ana elige A, ¿qué debería elegir Bob?_
> Si Ana elige A, la mejor opción para Bob es elegir B. Veamos por qué:

> En el escenario donde Ana ha elegido A, Bob tiene dos opciones:

>     Elegir A, lo que resulta en un pago de 1 para él.
>     Elegir B, lo que resulta en un pago de 3 para él.

> Dado que el objetivo de Bob es maximizar su propio pago, la opción que le da el mayor beneficio es elegir B (3 > 1). Por lo tanto, si Ana elige A, la mejor respuesta de Bob es elegir B.

> Es interesante observar cómo las decisiones en la teoría de juegos a menudo dependen de las elecciones previas de otros jugadores. En este caso, la elección óptima de Bob se basa directamente en la acción inicial de Ana. 🔄

