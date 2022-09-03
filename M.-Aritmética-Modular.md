Modular Arithmetics

A clock is a basic example of modulo arithmetics.

⏰ Hours are on module 12 (or 24), while minutes and seconds are on module 60.

En este caso el minuto zero y el minuto sesenta son congruentes: la aguja apunta al mismo sitio.

Dos números son congruentes si son iguales en la operación módulo.
```Ada
a mod m ≡ b mod m
aº ≡ bº 

a ≡ m mod b ⟺ ∃k∈ℤ, a-b = km
```
Es equivalente a la función resto. En números naturales:
```Ada
a mod m = a resto m = a rem m -- Reminder
⌊a∕m⌋+ rem
```
El resto r
```Ada
r ∈ [0,m) ⊂ ℕ
```
también se le llama el menor residuo (no negativo).

# Teorema Chino del Resto


También conocido como _**Teorema de Euler**_
```Ada
a ∈ ℤ
m ∈ ℕ⁺

si mcd(a,m)=1

aᶲ⁽ ºͫ⁾= 1 mod m
Φ(m) : funcion de Euler
```

# Pequeño Teorema de Fermat
Si n es un número primo que no divide al número a entonces:
```Ada
aⁿ⁻¹ ≡1 mod n
```

# Teorema de Wilson
Si n es un número primo, entonces 
```Ada
(n-1)! ≡ -1 mod n
```

# Enteros módulo p
Se representan
```
ℤ/p
a≡ b mod p ⟺ ∃𝑘∈ ℤ, a-b = 𝑘p


ℤ/p= {0,1,2,…,(p-1)}
```


# Tma de congruencia
```Ada

in modulo n:
a is congruent to r
⟺
n∣(a-r)
⟺
a ≡ r 	mod n
r̅={r, r±n, r±n²…}

a͞+͞b = a̅ + b̅




```