# Teoría de Números 
Number Th.

Properties of Numbers.

Each types satisfies a condition.

# Natural Numbers
`ℕ: {1,2,3,4,5…+1…}`

building block of Arithmetics

### Conmutativity
`a + b = b + a`    
`ab = ba`

### Associativity
`a+b+c = (a+b)+c = a+(b+c)`    
`abc  = a(bc) = (ab)c`

### Distribution
`a(b+c) = ab + ac`

## Well Ordering of ℕ 
Every ninety set of nonnegative integers has a least element.

* The set {2, 5, 7, 11} has a least element 2
* the infinite set {3n : n ∈ ℕ } = {3, 6, 9 …}


## Divisibility
Splitting up quantity of objects into equal sized groups
```Ada
8 / 3 = 2   ∹ 2

⚪️⚪️⚪️ 
⚪️⚪️⚪️    
⚪️⚪️

```

Resto = Leftover = excess

`n / d = m  ∹ r `


> * Let n,m ∈ ℕ. 
> * d divides n into m
> *  ⇒ d is a divisor of n

> `if ∃m ⟶ n= dm`

### d divides n
`d ∣ n `

####  If not:
`d ∤ n`

## Rules of divisivility 
```Ada
d₁ ∣ n ∧ d₂ ∣ n
⇒  d₁ + d₂ ∣ n


d ∣ n
⇒ d ∣ nm


d ∣ n ∧ n ∣ m 
⇒ d ∣ m


n ∣ m  ∧  m ∣ n
⇒ n = ± m

```






### Proofs
```C++
1)
d₁ ∣ n ∧ d₂ ∣ n ⇒  d₁ + d₂ ∣ n

a | n ⟹
a = pn

b | n ⟹
b = qn

a + b = pn + qn = n(p+q)
 m = p+q
 d = a + b



2)
d ∣ n
⇒ d ∣ nm

d ∣ n ⟺  n = dm
n·p = (dm)·p = d(mp)
⟺ 
d ∣ np






d ∣ n ∧ n ∣ m 
⇒ d ∣ m

n = dp
m = nq
m = (dp)q
m = d(pq)
∴ d ∣ m



n ∣ m  ∧  m ∣ n
⇒ n = ± m

m = an
n = bm
m = a(bm)
m = bam
1 = ba





d ∣ n
d ∤ m
d ∤ n+m









d, n ∈ ℕ
⟹ ∃! q, r : n = qd + r  |  0≤ r < d


if d > n
  q = 0
  r = n
 
if d ≤ n
	{n, n-d, n-2d …}
		The well Ordering Property:
		minimal in ℕ
		n - qd =: r
 
q : quotient
r: reminder

r = 0 ⟺ d ∣ n
```






# Integers 
ℤ: {…-1…-5,-4,-3,-2,-1,0,1,2,3,4,5… +1…}
Ger. Zahlen: numbers

# Rational 
ℚ: 𝕢=𝕫/𝕟

# Irrationals
Not ℚ

# Real numbers
```
ℝ:

∑𝕫ₙ•𝕓ⁿ
    𝕓∈ℕ
    𝕫∈:{-𝕓.,.𝕓}⊂ ℤ
    n∈ℤ

∀𝕣₁,𝕣₂∈ℝ∃𝕣₃∶𝕣₁<𝕣₃<𝕣₂ & 𝕣₃∈ℝ
⇒ℝecta ℝeal
```

# Completos/complejos 
```
c+s𝔦
   c ∈ ℝ
   s ∈ ℝ
   𝔦=√-1

ℕ⊂ℤ⊂ℚ⊂ℝ⊂ℂ

Evens
e:=2n

Odds
o:=2n+1
```

# Buen ordenamiento 
Todo subset de ℕ tiene un elemento menor.
```
∃𝘢∊ 𝕊⊂ℕ⁰ : ∀𝗇∊ 𝕊→𝘢≤𝗇
```

# Diophante equations
Ecuaciones con 
```
𝚊,𝚋,𝚌.,.𝚡,𝚢,𝚣 ∈ ℤ
```


# Diophante Aproximation
```
𝚊,𝚋,𝚌.,.𝚡,𝚢,𝚣 ∈ ℚ
```

# Primes

# Problemas Aditivos

# Algorítmica (criptográfica)


# La conjetura Binaria de Goldbach
```
∀𝕟∋ℕ∶𝕟>𝟸 
   ∃𝕡,𝕢∋𝓟𝓇𝒾𝓂ℯ𝓈:
     𝕟=𝕡+𝕢
```

# Riemann Hypothesis 
Expanded Zeta function to complex numbers.
The real part of any nontrivial zeros of the zeta function is 1/2


# Suma the los primeros n naturales 
```
1+2+3.+.n = n(n+1) / 2
```

# Mathematical induction
```
For integers
P(1)
P(k)⟶P(k+1)
```

# Representation
Place value system.
```
Base 10
 125 = 1∙100 + 2∙10 + 5∙1

   Basis representation theorem
      Each representation is unique 
N =  ∑aₙ∙bⁿ 
   |N|b 
N-1 = ∑aₙ∙bⁿ  -1
      |N-1|b ≤  |N|b 
      |1|b = 1 
```
