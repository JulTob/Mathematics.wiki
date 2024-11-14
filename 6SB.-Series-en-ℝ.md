# Series de números reales


# Series alternadas

# Series de términos no-negativos


# Convergencia absoluta y condicionaol

# Criterios de Dirichlet y de Abel

# Reordenación de series

# Producto de Cauchy de dos series





***
To prove the formula for the sum of a finite **geometric progression**, we want to show that:

```math
a + ar + ar^2 + \dots + ar^{n-1} = \frac{a(1 - r^n)}{1 - r},
```

where $( a )$ and $( r )$ are real numbers, and $( r \neq 1 )$.

### Step-by-Step Proof

1. **Define the Sum of the Series**:

   Let $( S )$ be the sum of the first $( n )$ terms of the geometric series:
   ```math
   S = a + ar + ar^2 + \dots + ar^{n-1}.
   ```

2. **Express $( S )$ as a Product**:

   Notice that each term in $( S )$ is multiplied by a successive power of $( r )$. We can factor out $( a )$ to rewrite $( S )$ as:
   ```math
   S = a(1 + r + r^2 + \dots + r^{n-1}).
   ```

3. **Multiply $( S )$ by $( r )$**:

   Consider $( rS )$, which is obtained by multiplying each term of $( S )$ by $( r )$:
   ```math
   rS = ar + ar^2 + ar^3 + \dots + ar^n.
   ```

   Notice that this new series $( rS )$ is similar to $( S )$ but shifted by one term. We can write this as:
   ```math
   rS = ar + ar^2 + ar^3 + \dots + ar^{n-1} + ar^n.
   ```

4. **Subtract $( rS )$ from $( S )$**:

   Now, subtract $( rS )$ from $( S )$ to eliminate all terms except the first term $( a )$ and the last term $( -ar^n )$:
   ```math
   S - rS = (a + ar + ar^2 + \dots + ar^{n-1}) - (ar + ar^2 + \dots + ar^{n-1} + ar^n).
   ```

   This simplifies to:
   ```math
   S - rS = a - ar^n.
   ```

5. **Factor Out $( S )$**:

   Now factor $( S )$ out on the left side:
   ```math
   S(1 - r) = a - ar^n.
   ```

6. **Solve for $( S )$**:

   Divide both sides by $( 1 - r )$ (noting that $( r \neq 1 )$ to avoid division by zero):
   ```math
   S = \frac{a(1 - r^n)}{1 - r}.
   ```

### Conclusion

We have shown that the sum of the first $( n )$ terms of a geometric series is:
```math
\boxed{a + ar + ar^2 + \dots + ar^{n-1} = \frac{a(1 - r^n)}{1 - r}},
```
as required.