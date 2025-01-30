# 📌 What is Abstract Algebra?


[<img 
src="https://img.youtube.com/vi/IP7nW_hKB7I/0.jpg"
alt="Maths" 
width = 200
align="right">](https://youtu.be/IP7nW_hKB7I)

Abstract Algebra is the study of sets and the operations defined on them, following specific rules. The key objects we study are:

1️⃣ Groups: A set with a single operation (like addition or multiplication) that follows four key properties.

2️⃣ Rings: A set with two operations, like addition and multiplication (e.g., integers).

3️⃣ Fields: A ring where division (except by zero) is possible (e.g., rational numbers).

```mermaid
---
config:
  look: handDrawn
  theme: dark
---
flowchart TD
div((("÷")))
mult((("✖")))
sum((("✚")))
set((("｛｝")))
style set fill:#900,stroke:#100,stroke-width:4px
style sum fill:#090,stroke:#010,stroke-width:4px
style mult fill:#009,stroke:#001,stroke-width:4px
style div fill:#504,stroke:#101,stroke-width:4px
style FIELD fill:#302,stroke:#f0f,stroke-width:7px
style RING fill:#005,stroke:#00f,stroke-width:7px
style GROUP fill:#050,stroke:#0f0,stroke-width:7px
style SET fill:#500,stroke:#f00,stroke-width:7px
subgraph FIELD
 subgraph RING
  subgraph GROUP
    direction TB
    subgraph SET
        direction RL
        set 
    end
    sum
   end
   mult
  end
div
end
```

# Groups

## **🎭 Puzzle #1: The Secret Handshake**

[<img 
src="https://img.youtube.com/vi/g7L_r6zw4-c/0.jpg"
alt="group1" 
width = 200
align="right">](https://youtu.be/g7L_r6zw4-c)

Imagine you join an **underground math society** 🤓📜, and they have a **secret handshake** to recognize each other. The handshake follows these rules:

- Every member starts with an **open hand, palm up**. 
  * $✋ = H_0$
- A handshake can be one of **two actions**:
  1. **Flip**: Turn your hand (palm up ↔ palm down). 
     * 🫳 ↔ 🫴
  2. **Rotate Fingers**: Open/Close your hand, thumb out.  
     * 👍 ↔ ✋

The goal is to __understand the difference__ and explore if these operations form a mathematical structure.

[<img 
src="https://img.youtube.com/vi/QudbrUcVPxk/0.jpg"
alt="group2" 
width = 200
align="right">](https://youtu.be/QudbrUcVPxk)

There are __four unique states__:
- $H_0$  = palm up, fingers up. ✋
- $H_1$  = palm up, fingers down. 👍
- $H_2$  = palm down, fingers up. 👎
- $H_3$ = palm down, fingers down. 🤚
```mermaid
---
config:
  look: handDrawn
  theme: dark
  
---
flowchart LR
    A@{ shape: circle, label: "H0✋" }
    B@{ shape: dbl-circ, label: "H1👍" }
    C@{ shape: dbl-circ, label: "H2👎" }
    D@{ shape: dbl-circ, label: "H3🤚" }
    A ==>|R| B 
    A ==>|F| D
    B ==>|R| A
    B ==>|F| C
    C ==>|R| D
    C ==>|F| B
    D ==>|R| C
    D ==>|F| A
    linkStyle 0,2,4,6 stroke: gold
    linkStyle 1,3,5,7 stroke: tomato
```
The **challenge**:
### 1. What happens if you do two flips in a row? 
   ```math
   🫴  ⟝𝐹⟶  🫳  ⟝𝐹⟶  🫴   = F + F = I
   ```
   Two flips bring you back to the original position.
### 2. What happens if you do two rotations in a row?  
   ```math
   ✋  ⟝𝑅⟶  ✊  ⟝𝑅⟶  ✋   = R + R = I
   ```
   You return to the starting position too.
### 3. Do flips and rotations **always** return to the original position eventually?   
   Only if both Rotations and Flips are even. 
   ```math
    R^{(2n)} + F^{(2m)} = I 　　n,m ∈ℕ
   ```
### 4. Is there a **set of moves** that form a **group**?  

A group needs four properties:

- ✅ Closure: If you perform $F$ or $R$, you stay within the four hand positions. 
- ✅ Identity Element: There must be a "do nothing" move (which is just keeping your hand still). $(I)$
- Inverse: Every action must have an undo.
  - ✅ $F$ is its own inverse: $F+F=I 👉 H_0 ( F+ F) =H_0​ 👉 F = ￢F$ 
  - ✅ $R$ is also its own inverse: $R+R 👉 H_0 ( R+ R) =H_0​ 👉 R = ￢R$ ​ 
  - ✅ Associativity: If you do three moves in a row, the order grouping shouldn’t matter. This works here! 






----

## **🧩 Puzzle #2: The Rubik's Cube Move**

[<img 
src="https://img.youtube.com/vi/yHq_yzYZV6U/0.jpg"
alt="Maths" 
width = 200
align="right">](https://youtu.be/yHq_yzYZV6U)

Now, let's take a **real-world example**: The **Rubik's Cube**. Each move of the cube (like rotating a face) is an **operation** that can be undone. 

### 🎯 Goal

Understanding how a sequence of moves on a Rubik’s Cube can form a group and how different subgroups exist within it.

This is an example of a **Group** because:
- There's a set of moves.
- You can "combine" moves (closure).
- There's a "neutral" move (identity).
- Every move has an "undo" (inverse).

[<img 
src="https://img.youtube.com/vi/TJAQNlGvfjE/0.jpg"
alt="Maths" 
width = 200
align="right">](https://youtu.be/TJAQNlGvfjE)

### 💡 Think about it:  
1. If you do **one move**, can you undo it with another move?  
   - Yes! If you rotate a face clockwise, you can then rotate it counterclockwise to go back to the previous shape. Mathematically, this means every element in the group has an **inverse**. For:
- $R$: Right face clockwise turn
- $R^{−1}$: Right face counterclockwise turn
- $U$: Upper face clockwise turn
- $U^{−1}$: Upper face counterclockwise turn
```math
R^{−1} \text{ undoes } R \text{  ,  } U^{−1} \text{ undoes } U
```
[<img 
src="https://img.youtube.com/vi/BwHspSCXFNM/0.jpg"
alt="Maths" 
width = 200
align="right">](https://youtu.be/BwHspSCXFNM)

2. Can you apply a sequence of moves to return to the original state?  
   - Well, if you can reverse any move, and if you started at the solved cubed state (Identity), of course you can go back to the original state! But there are many ways to do so, because for every Face Rotation $M$
```math
M^{−1} = M^{3}
```
[<img 
src="https://img.youtube.com/vi/TCcSZEL_3CQ/0.jpg"
alt="Maths" 
width = 200
align="right">](https://youtu.be/TCcSZEL_3CQ)

3. What is the **minimum number of moves** that return the cube to its original position?
  - A good guess is the inverse path we took to scramble it, but there might be a quicker way.
  - Some sequences have a natural order (like a cycle of length 6 for the sexy move $(RUR^{−1}U^{−1})$ ).
  - The maximum sequence length before a cube state repeats is God’s Number: $\color{gold}20$. This means any cube position can be solved in 20 moves or fewer!
However, some specific sequences repeat much sooner than that, especially when looking at smaller subgroups of the full Rubik’s Cube group.




***

# Subgroups 

## **🧩 Puzzle #3: The Sudoku Permutation Challenge**

### **🎯 Goal**
Understand how **permutations** and **subgroups** appear in Sudoku and how abstract algebra helps us analyze the possible number placements.


### **🤔 Thought Experiment**
Imagine you are solving a **partially filled Sudoku grid**. The key rule in Sudoku is: Each row, column, and 3×3 box must contain the **numbers 1–9 exactly once**.

Let's create a **4-Sudoku** (a mini Sudoku with a 4×4 grid) and explore how **permutations** and **group structures** appear! 🔢🎲  

---

## **📌 Step 1: Defining 4-Sudoku**
A **4×4 Sudoku** follows similar rules as a standard Sudoku but is simplified:
- We use **only the numbers {1, 2, 3, 4}**.
- Each row and column **must contain all four numbers exactly once**.
- Each **2×2 sub-grid** must also contain {1, 2, 3, 4} exactly once.

Here’s an example of a solved **4×4 Sudoku matrix**:

```math
\begin{array}{ccccc}
1 & 2 & \quad & 3 & 4 \\
3 & 4 & \quad & 1 & 2 \\
\quad & \quad & \quad & \quad & \quad \\
2 & 1 & \quad & 4 & 3 \\
4 & 3 & \quad & 2 & 1
\end{array}


```

---

## **📌 Step 2: Permutations in Sudoku**
Each **row** is a **permutation** of {1, 2, 3, 4}, meaning we can think of row swaps and number swaps as **elements of a group**.

- The **set of all possible row swaps** forms a **subgroup** of the **Symmetric Group \( S_4 \)**.
- The **set of all valid number swaps** within a row also forms a subgroup.

### **Example: Swapping Two Numbers**
Let's swap **1 and 3** in the first row:

\[
\begin{bmatrix}
\mathbf{3} & 2 & \mathbf{1} & 4 \\
3 & 4 & 1 & 2 \\
2 & 1 & 4 & 3 \\
4 & 3 & 2 & 1
\end{bmatrix}
\]

This is a **permutation of the first row**. The swap can be written using **cycle notation** as:

\[
(1 \quad 3)
\]

which means "swap 1 and 3." This is called a **transposition**, a basic element of permutation groups.

---

## **📌 Step 3: Checking Group Properties**
Now, let’s check if these swaps behave like a **group**:

1️⃣ **Closure**  
   - If we swap two numbers, we always end up with another valid permutation. ✅

2️⃣ **Identity Element**  
   - If we **do nothing**, the Sudoku grid remains unchanged. This is the **identity permutation** \( e \). ✅

3️⃣ **Inverses**  
   - If we swap **1 ↔ 3**, then swapping **1 ↔ 3** again brings us back. So, every move has an inverse. ✅

4️⃣ **Associativity**  
   - If we swap **(1 ↔ 3) first, then (2 ↔ 4)**, it's the same as doing both swaps in a different order. ✅

So, these swaps **form a subgroup of \( S_4 \)**, the group of all possible permutations of four elements!

---

## **📌 Step 4: Cyclic Permutations**
A more interesting type of swap is a **cyclic shift**. Instead of just swapping **two numbers**, let's **rotate three numbers**:

If we take:
\[
\begin{bmatrix}
1 & 2 & 3 & 4 \\
3 & 4 & 1 & 2 \\
2 & 1 & 4 & 3 \\
4 & 3 & 2 & 1
\end{bmatrix}
\]

And **cycle (1 → 2 → 3 → 1) in the first row**, we get:

\[
\begin{bmatrix}
\mathbf{2} & \mathbf{3} & \mathbf{1} & 4 \\
3 & 4 & 1 & 2 \\
2 & 1 & 4 & 3 \\
4 & 3 & 2 & 1
\end{bmatrix}
\]

This move can be written as the **cycle notation**:

\[
(1 \quad 2 \quad 3)
\]

Applying this **three times** brings us back to the original state. This means the order of this cycle is **3**, meaning if we apply it three times, we return to the original row.

---

## **🔍 Challenge for You!**
1. Try swapping **two entire rows** instead of just numbers in a row. Do the group properties still hold?  
2. Find a **sequence of swaps** that returns the grid to its original state.  
3. Can you prove that the **Sudoku permutations form a subgroup of \( S_4 \)**?

---

## **🚀 What's Next?**
Would you like to:
- Explore **Sudoku grid transformations as a matrix multiplication problem**?  
- Move to **another fun puzzle**, like **card shuffling** or **the 15-puzzle**?  
- Learn about **how these ideas connect to cryptography**?  

Let me know, and we’ll keep the fun going! 🎲🔥















[<img 
src="https://img.youtube.com/vi/vYKdh5oQ4Zw/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/vYKdh5oQ4Zw)



[<img src="https://img.youtube.com/vi/ORcMsKGzW3s/0.jpg"
width = 300 align="right">](https://youtu.be/ORcMsKGzW3s)

