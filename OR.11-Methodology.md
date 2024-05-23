# Methodology in Operational Research

In Operational Research (OR), a systematic methodology is essential for analyzing and solving problems effectively. This process typically involves three key steps: Observation, Definition, and Formulation.

## 1. Observation

**Definition:** Observation involves gathering data and understanding the problem context by closely examining the system under study.

### Key Activities:
- **Data Collection:** Gather relevant quantitative and qualitative data.
- **System Analysis:** Understand the components and dynamics of the system.
- **Identify Issues:** Recognize the main problems and constraints affecting the system.

### Practical Case: Supply Chain Management
- **Scenario:** A company wants to improve its supply chain efficiency.
- **Activities:** 
  - Collect data on supplier performance, transportation times, and inventory levels.
  - Analyze the flow of goods from suppliers to customers.
  - Identify bottlenecks and delays in the supply chain.

## 2. Definition

**Definition:** In the definition phase, the problem is clearly defined, including the objectives, constraints, and scope.

### Key Activities:
- **Problem Statement:** Clearly articulate the problem to be solved.
- **Objectives:** Define the goals, such as minimizing costs or maximizing efficiency.
- **Constraints:** Identify any limitations or restrictions, such as budget or resource availability.

### Practical Case: Project Scheduling
- **Scenario:** A construction company needs to complete a project on time and within budget.
- **Activities:**
  - Define the objective as minimizing the project duration.
  - Set constraints like budget limits and resource availability.
  - Create a clear problem statement: "Minimize the project duration while staying within budget and ensuring resource availability."

## 3. Formulation

**Definition:** Formulation involves developing a mathematical model that represents the problem, using the information gathered in the previous steps.

### Key Activities:
- **Model Selection:** Choose an appropriate modeling approach (e.g., linear programming, simulation).
- **Mathematical Representation:** Formulate the problem using mathematical expressions.
- **Assumptions:** Clearly state any assumptions made in the model.

### Practical Case: Workforce Scheduling
- **Scenario:** A hospital needs to schedule nurses to ensure 24/7 coverage.
- **Activities:**
  - **Model Selection:** Use linear programming to optimize the schedule.
  - **Mathematical Representation:** 

```math    
  \begin{array}{ll}
  \text{Maximize} & Z = \mathbf{c}^T \mathbf{x} \\
  \text{Subject to} & \mathbf{A} \mathbf{x} \leq \mathbf{b} \\
  & \mathbf{x} \geq 0
  \end{array}
```

- $\( Z \)$: Total cost
- $\( c_i \)$: Cost per nurse \(i\)
- $\( x_i \)$: Hours worked by nurse \(i\)
- $\( a_{ij} \)$: Availability of nurse \(i\) for shift \(j\)
- $\( b_j \)$: Minimum required staff for shift \(j\)
   - **Assumptions:** Assume that nurses can work multiple shifts and that their availability is known.

## Conclusion

The methodology in Operational Research provides a structured approach to problem-solving. By observing the system, defining the problem, and formulating a mathematical model, we can effectively analyze and solve complex problems.





***

# Variables, Decisions, and Parameters in Operational Research

In Operational Research (OR), understanding the different components of a model is crucial. These components include variables, decisions (controlled variables), and parameters (uncontrollable variables).

## Variables

**Definition:** Variables are elements that can change and take on different values within a model. They are typically categorized into decision variables and parameters.

### 1. Decision Variables (Controlled)

**Definition:** Decision variables are those variables that can be controlled or decided upon by the decision-maker. These are the variables we seek to optimize in OR models.

#### Characteristics:
- **Control:** Decision-makers have direct control over these variables.
- **Objective:** They are part of the objective function we aim to optimize.
- **Examples:** Quantity of products to produce, hours of labor to allocate, routes to take.

#### Practical Case: Production Planning
- **Scenario:** A factory needs to decide how many units of each product to produce to maximize profit.
- **Decision Variables:** 
  - $\( x_1 \)$: Number of units of Product 1 to produce.
  - $\( x_2 \)$: Number of units of Product 2 to produce.

#### Model:
$$
\begin{array}{ll}
\text{Maximize} & Z = p_1 x_1 + p_2 x_2 \\
\text{Subject to} & a_{11} x_1 + a_{12} x_2 \leq b_1 \\
                  & a_{21} x_1 + a_{22} x_2 \leq b_2 \\
                  & x_1, x_2 \geq 0
\end{array}
$$
- $\( Z \)$: Total profit
- $\( p_1, p_2 \)$: Profit per unit of Product 1 and Product 2
- $\( a_{ij} \)$: Resource consumption coefficients
- $\( b_j \)$: Available amount of resource \( j \)

### 2. Parameters (Uncontrollable)

**Definition:** Parameters are elements that cannot be controlled by the decision-maker. They are constants in the model that represent external conditions or inputs.

#### Characteristics:
- **Fixed Values:** Parameters are given and fixed within the context of the model.
- **External Influence:** They represent factors outside the control of the decision-maker.
- **Examples:** Market demand, production capacity, resource availability.

#### Practical Case: Inventory Management
- **Scenario:** A retailer needs to manage inventory levels considering market demand and holding costs.
- **Parameters:** 
  - $\( D \)$: Market demand for the product.
  - $\( H \)$: Holding cost per unit of inventory.
  - $\( C \)$: Cost per unit of product.

#### Model:
$$
\begin{array}{ll}
\text{Minimize} & TC = \frac{D}{Q} S + \frac{Q}{2} H \\
\text{Where} & Q = \sqrt{\frac{2DS}{H}}
\end{array}
$$
- $\( TC \)$: Total cost
- $\( Q \)$: Order quantity
- $\( S \)$: Ordering cost

## Conclusion

Understanding the roles of variables and parameters in OR models is essential for effective problem-solving. Decision variables are controlled by the decision-maker and are central to the optimization process, while parameters are uncontrollable and represent external conditions.



