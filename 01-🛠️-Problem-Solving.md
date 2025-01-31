<img src="https://media3.giphy.com/media/8qUjDf9PZlHZ6/giphy.gif?cid=790b7611d77f9f971c532c80e768ad5fd58ed37f3928ae8e&rid=giphy.gif&ct=g" 
width= 200 align="right">

📕 Math is $\color{gray}\text{The art of turning the universe into a solvable puzzle.}$ Many of our math problems, such as life, tend to break down into two big steps:

* ✒️ We model the messy real world into a simplified framework.
* 📐 We compute solutions within that framework.

# 1️⃣ Modelling

📗 The process where we take the messy, chaotic real world and force it to make sense:

- 📝 Express the situation with formulas 

- 🫀=♥️ Represent with the use of analogous Systems.
  - 🩻 The new system is valid if it mirrors some key aspects of the original. But only at those aspect.
<details><summary>📒</summary>
🧩 Modeling

A zookeeper wants to separate animals into enclosures so that no predators are with potential prey.   
How do we “encode” which species can’t coexist?

<details>
<summary>SOLUTION:</summary> 

This becomes a graph coloring problem (predator-prey pairs = edges).
By modeling it as a graph, we simplify real-life complexities into edges/nodes, then search for colorings to separate them.
```mermaid
---
config:
  look: handDrawn
  theme: dark
  
---
flowchart TD
    L@{ shape: dbl-circ, label: "🐆" }
    Z@{ shape: dbl-circ, label: "🦓" }
    C@{ shape: dbl-circ, label: "🐊" }
    P@{ shape: dbl-circ, label: "🐘" }
    T@{ shape: dbl-circ, label: "🐢" }
    G@{ shape: dbl-circ, label: "🐅" }
    L ==x Z 
    L ==x T
    C ==x Z
    C ==x T
    C ==x L
    G ==x P
    G ==x Z


    linkStyle 0,1,2,3,4,5,6 stroke: tomato
```

</details>
</details>




#  2️⃣ Computation 

🗝️ Once we have a system of relations (or equations, or a graph, or a set of conditions), we try finding the solving algorithm(s).

🔑 Algorithms are the sequence of instructions to execute to find the solution.

🔗 Algorithms are considered better when they have speed (less steps) ⚡ and precision (a more accurate answer) 🔍. 

<details><summary>📒</summary>
As you are working at a logistics company that delivers packages, you’re given a list of cities and travel-times between available airports. You should use it to design the new delivery route of your only plane. You need the fastest plane route visiting all the cities, and finishing where you started. 

This is famously the Traveling Salesman Problem.

QUESTION: What is the least time you need to visit all of them and be back to your starting point? (this is called a Hamiltonian Cycle) 

Modeling: Represent each city as a node, roads as edges with distances.

Computation: Searching for a minimal route can be done with approximate or exact algorithms.

We represent the times in the following diagram:

```mermaid
---
config:
  look: handDrawn
  theme: dark
  
---
flowchart TD
    M@{ shape: notch-rect, label: "Madrid" }
    P@{ shape: lean-r, label: "Paris" }
    B@{ shape: lean-l, label: "Berlin" }
    L@{ shape: rounded, label: "London" }
    R@{ shape: lin-rect, label: "Roma" }
    A@{ shape: delay, label: "Athens" }
    M <==>|2h| P 
    M <==>|2h:30m| L 
    M <==>|2h:30m| R 
    P <==>|1h:30m| B 
    P <==>|1h:15m| L 
    P <==>|2h| R 
    B <==>|1h:30m| L 
    B <==>|2h| R 
    B <==>|2h:30m| A
    L <==>|2h:30m| R
    R <==>|2h| A

```
<details>

<summary>SOLUTION: </summary>

We can find the time from one city, say Madrid, to all the destinations as follows:

|Route | Time |
|-------|------|
| M-P   | 2    |
| M-L   | 2.5  |
| M-R   | 2.5  |
| M-P-L | 2+1.2 =3.2 (X)  |
| M-P-R | 2+2 = 4 (X) |
| M-P-B | P: 3.5 |
| M-L-B | L: 4 (X) |
| M-R-B | L: 2.5 + 2 = 4.5 (X) |
| M-P-B-A | 3.5 + 2.5 = 6 (X) |
| M-R-A | 2.5 + 2 = 4.5 |

Here each chain of letters signals a route, and we can try getting to a city through different routes:
- We could go to London directly or through Paris. 
  - Madrid-Paris takes 2h.
  - Madrid-London takes 2h30m. 
  - Is it possible it would be faster by going through Paris?
    - Madrid-Paris-London takes 3h15m! ❌
    - So the Direct flight is better! We mark that one as the route Madrid-x-London
  - There are other paths that would end up in Paris, but as they are already over (or equal to) the 2h:30m time we already have, we may ignore these.


With this and equivalent tables for the other cities (left as an exercise) we can fill a Matrix / Table with the lesser of the paths from a city to another. We are not limited to choosing one city only once, so we could choose loops around them all that allows for a minimal loop that goes through all of them.

EXTRA QUESTION: What would be the loop's timing if you start from another city? 


</details>

</details>

🧷  Just as "finding your keys in the morning" can be subdivided into rooms, draws, and pockets, algorithms can be divided into smaller algorithms. And just as finding your keys, finding the answer to the problem can be just as tedious and frustrating 🧠🔑


## 📘 How do we make these steps happen?

🥋 Mathematicians don't just stumble onto the solution. There’s a method to this madness. Below are some of the tools from our mathematical repertoire:

- ## 🟥 Identify Elements (Variables)
  🤔 This is where we ask, “Who are the players in this game?” 

  - ### 🔴 Givens ${\color{Red} (Constants)}$
    📎 These are the elements that don't change during the game. Sometimes it's trivial, but at some instances it can be crucial to understand where are our foundations. 

  - ### 🔴 Choices ${\color{Red} (Parameters)}$
    📍 These are the things we have control over (the knobs we can turn). 

  - ### 🔴 Changes ${\color{Red} (Variables)}$
    📐 These are what fluctuate. Changes that can happen during the game.

  - ### 🔴 Chance  ${\color{Red} (Random Variables)}$
    🎲 The unpredictable. The dice rolls of the universe. Like stock prices, moods, or whether your cat will sit in the box or outside it.

- ## 🟪 Abstract the Elements

  📌 This is where we take complex real-world objects and simplify them until they only keep what we need. "Mathematical minimalism”, where you are left with only what is necessary:

  - ###  🟣 Use **simple** notation

    🖊️ This is very personal, but most mathematicians consider _simple_ to use individual symbols, as writing out everything in full sentences is just too much work (and they love Greek letters!).

  - ### 🟣 Turn ideas into algebra ${\color{Purple} (Relationships)}$

    🔍 Bring into focus how one element relates to another, or simply not at all, and how new elements can be set from these relationships.

  - ### 🟣 Make a Diagram 

    🖌️ Pictures can speak louder than symbols.

  - ### 🟣 Make a table
    📅 Take data of specific cases and order it.

- ## 🟦 Formulate a Model
  📇 We should craft the mathematical world we want to live in.

  - ### 🔵 Express Terms and Equations
    - #### 🔷 Terms
      🗄️ These are the composed objects that emerge from the combinations of the elements, even if the term is just one single element.
    - #### 🔷 Equations
      📒 When some terms are comparable to some other term, the way we can express this fact is with a comparison.    
      📒 We call these comparison between elements ${\color{Blue}Equations}$ when the comparison is clear, or ${\color{Blue}Inequations}$ when it's just bounded somehow. To be honest, most people call them _inequalities_, but I like "Inequations" better!

  - ### 🔵 Use Graphs and Plots
    📰 The use of visual aid is a must in many problems. Clarity and insight can come from representing terms in a certain way. A testament on the value of the arts for mathematics.

  - ### 🔵 Identify the type of equations 
    🔎 The way terms relate can be of some already known type. The ways we can solve the problem may be written somewhere out there, and there is no shame on getting help for it.
    > If I have seen further than others, it is because I have stood on the shoulders of giants. 
    > 📚 $Isaac$ $Newton$

- ## 🟩 Spot the **knowns** and **unknowns**
  - 🟢 Here, we become Sherlock Holmes 🕵️, finding out what pieces we have: the knowns; and what we’re still looking for: the unknowns. We may clarify, like a detective does, information about what is yet to be determined.

- ## 🟨 Recognize the familiar 
  - 🟡 Does this looks like that problem you solved already? 
  - 🟡 What area of mathematics deals with problems like this one?
  - 🟡 What are you certain you can solve? 
  - 🟡 What is out of your comfort zone? 
  

- ## 🟧 Try special cases
  - 🟠 Sometimes you have to play with toy versions of the problem to get insights. It's like practicing guitar scales before shredding a solo 🎸.  
  - 🟠 Try different values for the variables, look for other models that may be similar somehow, determine a simpler version of the algorithm.

- ## 🟥 Find patterns
  - 🔴 Find Insight
    🖇️ Try to connect the dots, maybe something will reveal itself that you didn’t expect. 
    > Eureka! 
    > $Archimedes$, in the bathtub 🛁.

- ## 🟫 Compare to analog problems
  - 🟤 Mathematicians love analogies. Compare complex problems to simpler ones.   
  - 🟤 Does the problem become simpler when you take away one element? What if you add one?

- ## 🟪 Insert something new
  🟣 Here’s where creativity comes in: what happens if you tweak something unexpected? Maybe add a new term to the equation? 🤯  
  🟣 This is where mathematicians get to be artists 🎨.

- ## 🟦 Take cases
  🔵 Break the problem into smaller, manageable chunks. If you can’t solve the whole puzzle, maybe you can solve one piece at a time 🧩.

- ## 🟩 Work backwards 
  - 🟢 Pretend you’ve already solved the problem and work your way back. This can be surprisingly effective (and is basically how detectives work in movies 🕶️).
  - 🟢 Do you know ONE solution to the problem? Try reasoning why that's a solution.

- ## 🟨 Intermediary goals
  - 🟡 Set checkpoints 🏁—because no one climbs a mountain 🏔️ all at once. Break the problem into smaller milestones.

- ## 🟧 Indirect reasoning
  Think outside the box 📦, or even better, think as if there is no box 🥄🕶️.

- ## 🟥 Induction
  🔴 Look at specific cases and ask, “What happens if we do this in general?” Try figuring out the rules of the universe from one drop of water 💧.

- ## 🟫 Confirm Answers 
  The moment of truth:
  - ### 🟤 **Check** your solution 
  - ### 🟤 Verify
    - 🤎 Mathematical Correctness ${\color{Orange} (Valid)}$
    - 🤎 Logical Correctness ${\color{Orange} (Soundness)}$
    - Verify it holds mathematically and logically. (Because nothing’s worse than an elegant answer that’s utterly wrong 🚫).

📘 We use a combination of these and more methods for different mathematical problems to arrive at satisfactory answers. Different problems may require different approaches, and skilled mathematicians use a toolkit of methods to tackle a wide range of challenges. 

📙 At the end of the day, mathematicians mix and match these techniques like chefs in a kitchen 🍳—different problems, different methods, but always with the goal of cooking up something satisfying.

