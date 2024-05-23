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

Use these notes to guide your study and application of OR methodologies. Happy studying! 📚✨
