> ___The integers came from God, everything else is man-made.___   
> - Leopold Kronecker

# Natural Numbers
 ```R
 
 ℕ⁰ = {0,1,2,3,4,5,6,7,8...}
 ℕ⁺ =   {1,2,3,4,5,6,7,8...}
 
 ```

# Sucesión
La Sucesión de un elemento `𝚗∈ℕ⁰`
```Ada
∀𝚗{∃𝑠(𝚗)}
   𝑠(𝚗): ℕ⟶ℕ  -- (ℕ)<ℕ>
   
   𝚗≠𝚖 ⇒ 𝑠(𝚗)≠𝑠(𝚖)    -- Inyectiva

```


# Suma de Números Naturales
```Ada
𝚖+1 = 𝑠(m)
𝚖+𝚗 = 𝑠(𝑠(𝑠(𝑠(𝑠(...𝑠(𝚖)｠⃨｠= 𝑠ⁿ(𝚖)
      ︸𝚗 iteraciones
𝚖+𝑠(𝚗) = 𝑠(𝚖+𝚗)
```
```Ada
function addition(n,m : Natural)return Natural is
   begin
   if m = 1 then return natural'succ(n);
     else return natural'succ(addition(n,m-1));
     end if;
   end addition;
```
```Ada
0  1  2  3  4  5  6   
┠──╂──╂──╂──╂──╂──╂╌╌╌
𝑠(𝚗)
↓  ↓  ↓  ↓  ↓  ↓  ↓
1  2  3  4  5  6  7
┠──╂──╂──╂──╂──╂──╂╌╌╌
```
##  Propiedades
 ```Ada
Conmutativa
 𝚖﹢𝚗＝𝚗﹢𝚖
 𝑎＋𝑏＝𝑏＋𝑎

Asociativa
 (𝑎＋𝑏)＋𝑐＝𝑎＋(𝑏＋𝑐)
 (𝚖﹢𝚗)＋𝚙＝𝚖＋(𝚗﹢𝚙)

Cancelativa
  𝚖＋𝚙＝𝚗＋𝚙 ⟹ 𝚖－𝚗
```






# Producto de Naturales
Se define por recurrencia
```Ada
 𝚖·𝟷＝𝚖
 𝚖·𝑠(𝚗)＝𝚖·𝚗﹢𝚖
```
```Ada
function producto(n,m : Natural) return Natural is
   begin
   if n = 1 then return m;
     else return producto(n-1,m)+m;
     end if;
   end producto;
```
```R
0   1   2   3   4   5   6   
┠───╂───╂───╂───╂───╂───╂╌╌╌
⨉𝚖 ↓
0   𝚖   𝟸𝚖  𝟹𝚖  𝟺𝚖  𝟻𝚖   𝟼𝚖 
┠───╂───╂───╂───╂───╂───╂╌╌╌
```
```R
0   1   2   3   4   5   6   
┠───╂───╂───╂───╂───╂───╂╌╌╌
⬛️  🟦  🟩   🟨  🟧  🟥   🟪
⨉2
0   1   2   3   4   5   6   7   8   9   10  11  12 
┠───╂───╂───╂───╂───╂───╂───╂───╂───╂───╂───╂───╂─╌╌╌
⬛️      🟦      🟩       🟨      🟧       🟥      🟪
```
##  Propiedades
 ```Ada
Distributiva
 𝚙(𝚖﹢𝚗)＝𝚙𝚗﹢𝚙𝚖＝(𝚖﹢𝚗)𝚙

Asociativa
 (𝚖𝚗)𝚙＝𝚖(𝚗𝚙)=𝚖𝚗𝚙

Conmutativa
  𝚖𝚗＝𝚗𝚖

Cancelativa
  𝚖𝚗＝𝚖𝚙 ⟹ 𝚗＝𝚙
```










# Potencias de números naturales
Se define recurrentemente como
```Ada
 𝚖⁰＝1
 𝚖ˢ⁽ⁿ⁾＝𝚖ⁿ·𝚖
```
```Ada
function potencia(base,power : Natural) return Natural is
   begin
   if power = 1 then return base;
     else return potencia(base,power-1)*power;
     end if;
   end potencia;
```
##  Propiedades
 ```Ada

 𝚖ⁿ×𝚖ᵖ＝𝚖ⁿ⁺ᵖ

 (𝚖ⁿ)ᵖ＝𝚖ⁿᵖ

 𝚖ᵖ×𝚗ᵖ＝(𝚖𝚗)ᵖ
```
```R
0   1   2   3   4   5   6   
┠───╂───╂───╂───╂───╂───╂╌╌╌
⬛️  🟦  🟩   🟨  🟧  🟥   🟪
╱╲2
0   1   2   3   4   5   6   7   8   9   10  11  12  13  14  15  16 
┠───╂───╂───╂───╂───╂───╂───╂───╂───╂───╂───╂───╂───╂───╂───╂───╂╌╌╌
⬛️  🟦          🟩                   🟨                          🟧    
```











# Ordenación de los Números Naturales
```Ada
𝚖﹤𝚗 :
  ∃𝚙 | 𝚖＋𝚙=𝚗
```
## Propiedad de la Tricotomía
```Ada
∀𝚖 ∧ ∀𝚗 {
  𝚖﹤𝚗 ∨ 𝚖＝𝚗 ∨ 𝚖﹥𝚗
  }
```

# Relación ≤ ≥
```Py
𝚖≤𝚗 : { 𝚖<𝚗 ∨ 𝚖=𝚗}
𝚖≥𝚗 : { 𝚖>𝚗 ∨ 𝚖=𝚗}
```
## Reglas
```Py
𝚖≤𝚗 ⟹ 
   𝚖+𝚙 ≤ 𝚗+𝚙
   𝚖·𝚙 ≤ 𝚗·𝚙   𝚖,𝚗,𝚙∊ℕ
```
* Reflexiva
  - 𝚖≤𝚖
* Antisimétrica
  - { m≤n ∧ n≤m } ⟹ m=n
* Transitiva
  - { m≤n ∧ n≤𝚙 } ⟹ m≤𝚙


# Principio de buena Ordenación
> El conjunto ℕ con la relación ≤ es un conjunto bien ordenado.


# ℕ como semianillo
El conjunto ℕ de los números naturales es un semianillo ordenado conmutativo y con unidad.
- `≤`
- `＋`
  - Asociativa
  - Conmutativa
- `×`
  - Asociativo
  - Distributivo en `＋`
  - Conmutativo
- `𝟷`
  - `𝟷×n = n`





# Principio de Inducción
```Ada

𝚗 ∊𝔸 ⊂ℕ
𝑃(𝚗) : Aplicación Inyectiva
𝚗₀: 𝑃(𝚗)		-- 𝚗₀, el primer elemento de 𝔸 (0 o 1 típicamente) cumple la propiedad sobre 𝚗
𝚗:𝑃(𝚗) → 𝚗+1:𝑃(𝚗)	-- si 𝚗 cumple la propiedad, implica que 𝚗+1 también cumple la propidad

∴∀𝚗 ∶ 𝑃(𝚗)		-- Entonces todo 𝚗 cumple la propiedad 

☞🁣 🁤 🁥 🁦 🁧 🁨 🁩 🁪 🁫 🁬 🁭 🁮 🁯 🁰 ... 🂑 🂒 🂓

```


# Axiomas de Peano
Generalización del principio de inducción.
```Ada
𝚗∊ℕ
𝑠: ℕ⟶ℕ	
| ∀𝚗( ∃!𝚖 := 𝑠(𝚗)	-- Aplicación inyectiva, solo existed un 𝑠(𝚗) por cada 𝚗
| 𝚗₀∊ℕ | ∀𝚗[ 𝑠(𝚗)≠𝚗₀ ]	-- Define la suma
| 𝕌⊂ℕ:
  | 𝚗₀∊𝕌
  | 𝚗∊𝕌⟶𝑠(𝚗)∊𝕌

∴ 𝕌＝ℕ
```

# Cardinales finitos
# Conjuntos finitos
# Conjuntos infinitos


# Exercises
## Order Relation
- Well Ordering Axiom
  - _Every nonempty subset of the set of nonnegative integers contains a **smallest** element._

Demostrar por inducción:

```Ada
1+2+3+...+n = n(n+1)/2
```
```Ada
-- Para n=1
1 = 1(1+1)/2 = 1(2)/2 = 1 ✔
-- Para n+1
1+2+3+...+n + n+1 = (n+1)(n+2)/2
n(n+1)/2 + n+1 = (n+1)(n+2)/2
n(n+1) + 2n+2 = (n+1)(n+2)
n²+n+2n+2 = n²+2n+n+2
n²+3n+2 = n²+3n+2 ✓
```