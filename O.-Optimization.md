# Optimización

# Teoría de Juegos

## Árboles de Juego

Representan las decisiones y sus posibles consecuencias.

## Conjuntos de Información: 

Indican qué información tienen los jugadores en cada punto del juego.

## Estrategias: 
Planes de acción que define cada jugador.

### Ejercicio
Imagina un juego simple entre dos jugadores, Ana y Bob, que se turnan para elegir entre dos opciones: A o B. El juego se desarrolla en dos etapas:

- En la primera etapa, Ana elige entre A o B sin que Bob lo sepa.
- En la segunda etapa, Bob elige, sabiendo lo que Ana eligió.

Los pagos dependen de las combinaciones de elecciones. Aquí hay un ejemplo de matriz de pagos:

Ana \ Bob | A | B
----------|---|----
A | 2,1 | 0,3
B | 3,0 | 1,2

1. Dibuja el Árbol de Juego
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