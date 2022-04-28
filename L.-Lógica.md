# Math Logic

The realm of Logic
```Ada
𝕃:= {𝚃𝚛𝚞𝚎, 𝙵𝚊𝚕𝚜𝚎} = {1,0}
```

# Logic Statements 
Those statements which can be assigned a truth value. 
```Ada
𝚙∈𝕃
```

# Logic Operations

## Negation
```Ada
¬1 = 0
¬0 = 1
```

## Conjunction
```Ada
𝚙⋀𝚚 ┃𝚙 ┃ 𝚚
╶╶╶╶╶╶╶╶╶╶╶
0   ┃0 │ 0
0   ┃0 │ 1
0   ┃1 │ 0
1   ┃1 │ 1 
```

* Series circuit
* AND
* &

## Disjunction
```Ada
𝚙⋁𝚚 ┃𝚙 ┃ 𝚚
╶╶╶╶╶╶╶╶╶╶╶
0   ┃0 │ 0
1   ┃0 │ 1
1   ┃1 │ 0
1   ┃1 │ 1 
```

* Parallel circuit
* OR 
* ||

## Tautology 
```Ada
1 for all 𝚙
𝚙⋁¬𝚙 ┃𝚙 
╶╶╶╶╶╶╶╶╶╶╶
1    ┃0 
1    ┃1 
```

## Contradiction 
```Ada
0 for all 𝚙
𝚙⋁¬𝚙 ┃𝚙 
╶╶╶╶╶╶╶╶╶╶╶
0    ┃0 
0    ┃1 
```

## Equivalence
```Ada
𝚙⇔𝚚 ┃𝚙 ┃ 𝚚
╶╶╶╶╶╶╶╶╶╶╶
1   ┃0 │ 0
0   ┃0 │ 1
0   ┃1 │ 0
1   ┃1 │ 1 
```
𝚙 has the same value as 𝚚 for all possible truth values.
Simplification is a kind of equivalence.

## Conditional
```Ada
𝚙⟶𝚚┃𝚙 ┃ 𝚚
╶╶╶╶╶╶╶╶╶╶╶
0   ┃0 │ 0
1   ┃0 │ 1
1   ┃1 │ 0
1   ┃1 │ 1 
```

Implication
```Ada
𝚙⟹𝚚
Implies tautologically(the conditional is always true).
```

# Deduction rules
## Modus ponens
```
1. 𝚙⟶𝚚
2. 𝚙
3. :: 𝚚
```

## Chain syllogism 
```Ada
1. 𝚙⟶𝚚
2. 𝚚⟶𝚛
3. :: 𝚙⟶𝚛
```

## Reductio ad Absurdum
```Ada
1. 𝚙⟶𝚚
2. 𝚙⟶¬𝚚
3. ∷¬𝚙
```
