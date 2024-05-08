# The Simplex Method

> In geometry, a simplex (plural: simplexes or simplices) is a generalization of the notion of a triangle to arbitrary dimensions.
>  The simplex is so-named because it represents the simplest possible polytope in any given dimension.
> - Wikipedia

🐝 The Simplex Method is a popular algorithmic approach in linear programming used to find the optimal solution to linear inequalities. 

🐛 It was developed by George Dantzig in 1947 and has since been foundational in solving problems in operations research, economics, and engineering.


🐌 Linear programming involves maximizing or minimizing a linear objective function, subject to a set of linear constraints. The constraints typically define a feasible region, and the Simplex Method navigates through vertices of this region to find the best value of the objective function.


# 1. Standard Form Conversion
First, ensure that all the linear programming problem is converted into standard form. This typically means that all constraints are inequalities and are non-negative.

# 2. Setting Up the Initial Simplex Tableau
Begin with an initial solution that is easy to compute, such as letting all variables but the slack variables be zero.

# 3. Pivoting
The core operation in the Simplex algorithm involves pivoting to move from one vertex of the feasible region to a neighboring vertex, improving the objective function's value with each move.

# 4. Optimality Check
After each pivot, check if the current vertex is optimal. If no coefficients of the objective function in the tableau are negative, the current solution is optimal.

```mermaid
graph TD;
    A[Start] --> B[Convert to Standard Form];
    B --> C[Set up Initial Simplex Tableau];
    C --> D{Check Optimality};
    D -- No negative coefficients --> E[Optimal Solution Found];
    D -- Negative coefficients exist --> F[Perform Pivoting];
    F --> G[Update Tableau];
    G --> D;
    E --> H[End Process];
```


----
# Simple Example  
Maximize: $Z = 3x_1 + 5x_2$   
Subject to:
- $x_1 + 2x_2 ≤ 8$
- $4x_1 + 2x_2 ≤ 12$
- $x_1, x_2 ≥ 0$