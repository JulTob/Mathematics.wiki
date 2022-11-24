El circuito siguiente representa una fuente de corriente controlada por tensión. Obtenga el valor de la corriente Io en función de la tensiónV1 y de las resistencias. ¿Depende la corriente del valor de la carga RL? 

```
🔴 V₁
│
🟧2R 
│
├🟨R───╮
│⠀⠀⠀⠀⠀│
└┤╲⠀ ⠀│
 │∓⟩──┼───🟢V₀
┌┤╱ ⠀⠀│
│⠀⠀⠀⠀⠀│
├🟨R───╯
│
├──────┐↴I₀
🟧2R   🟦 Rʟ
│      ⏚
⏚
```










Plantee las ecuaciones de malla en términos de las corrientes de malla I1, I2 en el siguiente circuito. Especifique el valor de las tensiones en las bobinas en función de las mismas corrientes I1, I2.
DATOS: Vs= 180 ∟0° (V); M=4H; L1 =5H; L2 =6H; R=10 Ω; C=1mF; w=20rad/s

```Ada
              M
            ◯⇄🧲⇄◯
┌───────🟪L1───┬──🟦L2───┐
🔋∿Vs         🟩R        🟨C
└─────────────┴──────────┘
```










El circuito mostrado ha estado durante mucho tiempo con el interruptor en la posición A. En el instante t=0, el interruptor pasa a la posición B. Calcular como evoluciona la tensión en bornes del condensador Vc(t) para t ≥0.

```Ada
-- R= 10kΩ C= 1 μF --
🔴12V
│
🟧R
│ 
│ A  
╰╺╺╺──🟨2R──┐
┋B ⤶t=0   ​ │
├──────────┤
🟧R     VC±🟩C
├──────────┘
⏚

```














a) Obtenga la función de transferencia Z(s)=VS(s)/Ii(s), donde VS(s) es la transformada de Laplace de la tensión vS(t) y Ii(s) es la transformada de Laplace de la corriente Ii(t). Esta función representa la impedancia de entrada. Encuentre el valor de L que hace que dicha impedancia no dependa de s (1,5 puntos)

```Ada
  Ii⟶
┌──────────┬──🟦L───┐
🔋∿Vs      🟩R      │ 
│          │       🟩R
│          🟧C      │
└──────────┴────────┘
```
