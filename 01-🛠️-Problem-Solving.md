<img src="https://media3.giphy.com/media/8qUjDf9PZlHZ6/giphy.gif?cid=790b7611d77f9f971c532c80e768ad5fd58ed37f3928ae8e&rid=giphy.gif&ct=g" 
width= 200 align="right">

> $\color{white}\text{“The utmost abstractions }$ 
> $\color{white}\text{ are the true weapons}$ 
> $\color{white}\text{ with which to control}$ 
> $\color{white}\text{ our thought}$ 
> $\color{white}\text{ of concrete fact.”}$  
> - $\color{white}\text{Alfred North Whitehead}$





📕 Math is $\color{gray}\text{The art of turning the universe into a solvable puzzle.}$ Many of our math problems, such as life, tend to break down into two steps:
1. ###  ✒️ Modeling: 
  - Simplify and capture reality within a clear, abstract framework. 
2. ### 📐 Computation:
  - Develop algorithms and methods to find solutions within that framework.


# 1️⃣ Modelling

📗 Modeling is the process of taking chaotic real-world situations and distilling them into precise mathematical representations. This step involves two major actions:
- 📝 Express the situation 
  - Use formulas and symbols to capture the essence of the problem.  

- 🫀=♥️ Represent with analogous Systems.
  - 🩻 The new system is valid if it mirrors some key relationships, mapping the original scenario onto a simplified model.

<details><summary>📒 Example: The Zookeeper Problem </summary>
🧩 Modeling

Imagine a zookeeper who needs to separate animals into enclosures so that no predator is placed with its prey. To “encode” which species can’t coexist, we can model the situation as a graph coloring problem.

<details>
<summary>SOLUTION:</summary> 
- Modeling Insight:
  - Represent each species as a node.
  - Draw a red edge between two nodes if the corresponding species should not be together.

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
    G@{ shape: dbl-circ, label: "🐅" }
    T@{ shape: dbl-circ, label: "🐢" }
    C ==x T
    L ==x T
    C ==x L
    G ==x P
    L ==x Z 
    C ==x Z


    G ==x Z
    linkStyle 0,1,2,3,4,5,6 stroke: tomato

    classDef E1 fill:#500,stroke:#A00,stroke-width:2px;
    class L,G E1
    classDef E2 fill:#050,stroke:#0A0,stroke-width:2px;
    class Z,T,P E2
    classDef E3 fill:#005,stroke:#00A,stroke-width:2px;
    class C E3
```

</details>
</details>




#  2️⃣ Computation 

🗝️ Once we have a model (of relations, or equations, or a graph, or a set of conditions...), we try finding the solving algorithm(s).

🔑 Algorithms are the sequence of instructions to execute to find the solution.

🔗 Algorithms are considered better when they have speed (less steps) ⚡ and precision (a more accurate answer) 🔍. 

<details><summary>📒 Example: The Traveling Salesman Problem (TSP)</summary>
Consider a logistics company that must design an optimal delivery route for its only plane. Given a list of cities and the travel times between them, the task is to find the fastest route that visits all cities and returns to the start (a Hamiltonian cycle).

This is famously the Traveling Salesman Problem.

Modeling: Represent each city as a node, routes as edges with distances.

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

<details>

<summary> Algorithm (Ada) </summary>

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;

procedure Traveling_Salesman is

   -- 1. Define the Set of Cities
   type City is (Madrid, Paris, Berlin, London, Rome, Athens);
   subtype City_Index is City;

   -- 2. Define "Infinity" for Unreachable Paths
   Infinity : constant Integer := 10_000;
      -- A large number representing "unreachable"


   -- 3. Define the Distance Matrix (Graph Representation)
   type Distance_Matrix_Type is array (City_Index, City_Index) of Integer;
   Distance_Matrix : Distance_Matrix_Type :=
     ((  Infinity, 120, Infinity, 150, 150, Infinity),  -- Madrid
      (120,   Infinity,  90,  75, 120, Infinity),      -- Paris
      (Infinity,  90,  Infinity,  90, 120, 150),      -- Berlin
      (150,  75,  90,   Infinity, 150, Infinity),      -- London
      (150, 120, 120, 150,   Infinity, 120),           -- Rome
      (Infinity, Infinity, 150, Infinity, 120,  Infinity)); -- Athens

   -- 4. Define a Structure to Track a Path and Its Cost
   type Path_Array is array (1 .. City'Pos(Athens) + 1) of City;
   type Tour is record
      Current_City : City;
      Cost_So_Far : Integer;
      Path : Path_Array;
      Depth : Integer;  -- Number of cities visited
   end record;

   -- 5. Store the Best Tour Found
   Best_Cost : Integer := Infinity;
   Best_Path : Path_Array;

   -- 6. Procedure to Print a Matrix (for visualization)
   procedure Print_Matrix(Matrix : Distance_Matrix_Type; Title : String) is
   begin
      Put_Line(Title);
      for C in City loop
         for D in City loop
            if Matrix(C, D) = Infinity then
               Put(" INF "); -- No direct path
            else
               Put(Integer'Image(Matrix(C, D)) & " ");
            end if;
         end loop;
         New_Line;
      end loop;
      New_Line;
   end Print_Matrix;

   -- 7. Function to Find the Shortest Hamiltonian Cycle (Recursive Search)
   type Visited_Set is array (City) of Boolean;

   procedure Find_Shortest_Cycle(Current_Tour : in Tour; Visited : in out Visited_Set) is
   begin
      -- If all cities have been visited, return to Madrid
      if Current_Tour.Depth = City'Pos(Athens) then
         declare
            Final_Cost : Integer := Current_Tour.Cost_So_Far + Distance_Matrix(Current_Tour.Current_City, Madrid);
         begin
            if Final_Cost < Best_Cost then
               Best_Cost := Final_Cost;
               Best_Path := Current_Tour.Path;
               Best_Path(Current_Tour.Depth + 1) := Madrid; -- Completing the cycle
            end if;
         end;
         return;
      end if;

      -- If the current cost exceeds the best known solution, prune this path
      if Current_Tour.Cost_So_Far >= Best_Cost then
         return;
      end if;

      -- Try visiting each unvisited city
      for Next in City loop
         if not Visited(Next) and then Distance_Matrix(Current_Tour.Current_City, Next) < Infinity then
            declare
               Next_Tour : Tour;
            begin
               -- Move to the next city
               Next_Tour.Current_City := Next;
               Next_Tour.Cost_So_Far := Current_Tour.Cost_So_Far + Distance_Matrix(Current_Tour.Current_City, Next);
               Next_Tour.Path := Current_Tour.Path;
               Next_Tour.Path(Current_Tour.Depth + 1) := Next;
               Next_Tour.Depth := Current_Tour.Depth + 1;

               -- Mark as visited
               Visited(Next) := True;
               Find_Shortest_Cycle(Next_Tour, Visited);
               Visited(Next) := False; -- Unmark for other possibilities
            end;
         end if;
      end loop;
   end Find_Shortest_Cycle;

   -- 8. Main Execution: Solve the TSP Problem
begin
   -- Step 1: Print Initial Distance Matrix
   Print_Matrix(Distance_Matrix, "Initial Distance Matrix (Direct Flights Only):");

   -- Step 2: Apply Floyd-Warshall Algorithm to Compute Shortest Paths Between Cities
   for Via in City loop
      for From in City loop
         for To in City loop
            if (Distance_Matrix(From, Via) /= Infinity and Distance_Matrix(Via, To) /= Infinity) then
               if Distance_Matrix(From, Via) + Distance_Matrix(Via, To) < Distance_Matrix(From, To) then
                  Distance_Matrix(From, To) := Distance_Matrix(From, Via) + Distance_Matrix(Via, To);
               end if;
            end if;
         end loop;
      end loop;
   end loop;

   -- Step 3: Print Final Distance Matrix After Shortest Path Computation
   Print_Matrix(Distance_Matrix, "Final Distance Matrix (All-Pairs Shortest Paths):");

   -- Step 4: Solve TSP from Madrid Using Recursive Pruning
   declare
      Start_Tour : Tour;
      Visited : Visited_Set := (others => False);
   begin
      Start_Tour.Current_City := Madrid;
      Start_Tour.Cost_So_Far := 0;
      Start_Tour.Path := (others => Madrid);  -- Initialize path
      Start_Tour.Path(1) := Madrid;
      Start_Tour.Depth := 1;
      Visited(Madrid) := True;

      Find_Shortest_Cycle(Start_Tour, Visited);
   end;

   -- Step 5: Output the Result in Hours and Minutes
   Put_Line("Minimum travel time for the optimal round-trip: " &
            Integer'Image(Best_Cost / 60) & " hours " &
            Integer'Image(Best_Cost mod 60) & " minutes");

   -- Step 6: Print the Optimal Path Taken
   Put_Line("Optimal route: ");
   for I in 1 .. City'Pos(Athens) + 1 loop
      Put(City'Image(Best_Path(I)) & " → ");
   end loop;
   Put_Line("");
end Traveling_Salesman;

```

</details>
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
    📍 These are the things we have control over: the knobs we can turn. 

  - ### 🔴 Changes ${\color{Red} (Variables)}$
    📐 These are what fluctuate. Modifications that can happen during the game.

  - ### 🔴 Chance  ${\color{Red} (Random Variables)}$
    🎲 The unpredictable. Elements representing uncertainty, like dice rolls or stock prices.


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
    > $\color{#A00}\text{If I have seen further than others,}$ 
    > $\color{#A00}\text{it is because I have stood }$
    > $\color{#A00}\text{on the shoulders of giants.}$ 
    >> 📚 $\color{#A00}\text{Isaac Newton}$

- ## 🟩 Spot the **knowns** and **unknowns**
  - 🟢 Like a detective, list the facts you have and what you need to uncover. 🕵️ Finding out what pieces we have: the knowns; and what we’re still looking for: the unknowns. We may clarify, like a detective does, information about what is yet to be determined.

- ## 🟨 Recognize the familiar 
  - 🟡 Does this looks like that problem you solved already? 
  - 🟡 What area of mathematics deals with problems like this one?
  - 🟡 What are you certain you can solve? 
  - 🟡 What is out of your comfort zone? 
  

- ## 🟧 Try special cases
  - 🟠 Sometimes you have to play with toy versions of the problem to get insights. It's practicing guitar scales before shredding a solo 🎸.  
  - 🟠 Try different values for the variables, look for other models that may be similar somehow, determine a simpler version of the algorithm.

- ## 🟥 Find patterns
  - 🔴 Find Insight
    🖇️ Try to connect the dots, maybe something will reveal itself that you didn’t expect. 
    > $\color{#0A0}\text{Eureka!}$ 
    >> $\color{#0A0}Archimedes$ (in the bathtub 🛁).

- ## 🟫 Compare to analog problems
  - 🟤 Mathematicians love analogies. Compare complex problems to simpler ones.   
  - 🟤 Does the problem become simpler when you take away one element? What if you add one?

- ## 🟪 Insert something new
  🟣 Here’s where creativity comes in: what happens if you tweak something unexpected? Maybe add a new term to the equation? 🤯  
  🟣 This is where mathematicians get to be artists 🎨.

- ## 🟦 Take cases
  🔵 Break the problem into smaller, manageable chunks. If you can’t solve the whole puzzle, maybe you can solve one piece at a time 🧩.

- ## 🟩 Work backwards 
  - 🟢 Try to Reverse Engineer the problem.
  - 🟢 Pretend you’ve already solved the problem and work your way back. This can be surprisingly effective (and is basically how detectives work in movies 🕶️).
  - 🟢 Do you know ONE solution to the problem? Try reasoning why that's a solution.

- ## 🟨 Intermediary goals
  - 🟡 Set checkpoints 🏁, because no one climbs a mountain 🏔️ all at once. Break the problem into smaller milestones.

- ## 🟧 Indirect reasoning
  Think outside the box 📦, or even better, think as if there is no box 🥄🕶️.

- ## 🟥 Induction
  - 🔴 Look at specific cases and ask, “What happens if we do this in general?” Try figuring out the rules of the universe from one drop of water 💧.

- ## 🟫 Confirm Answers 
  The moment of truth:
  - ### 🟤 **Check** your solution 
  - ### 🟤 Verify
    - 🤎 Mathematical Correctness ${\color{Orange} (Valid)}$
    - 🤎 Logical Correctness ${\color{Orange} (Soundness)}$
    - Verify it holds mathematically and logically. (Because nothing’s worse than an elegant answer that’s utterly wrong 🚫).

📘 We use a combination of these and more methods for different mathematical problems to arrive at satisfactory answers. Different problems may require different approaches, and skilled mathematicians use a toolkit of methods to tackle a wide range of challenges. 

📙 At the end of the day, mathematicians mix and match these techniques like chefs in a kitchen 🍳—different problems, different methods, but always with the goal of cooking up something satisfying.


# 🐣 How to self-explain
🐥 To improve your understanding of a proof, there is a series of techniques
you should apply.     

- 🦉 After reading each line:
  * 🦚 Try to identify and elaborate the main ideas in the proof.
  * 🪿 Attempt to explain each line in terms of previous ideas. These may be ideas from the information in the proof, ideas from previous theorems/proofs,
or ideas from your own prior knowledge of the topic area.
  * 🦢 Consider any questions that arise if new information contradicts your
current understanding.
Before proceeding to the next line of the proof you should ask yourself
the following:
* 🦆 Do I understand the ideas used in that line? 
* 🦩 Do I understand why those ideas have been used?
* 🐓 How do those ideas link to other ideas in the proof, other theorems, or
prior knowledge that I may have?
* 🦤 Does the self-explanation I have generated help to answer the questions
that I am asking?
🐦‍🔥 By engaging in self-explanation, you deepen your understanding and ensure that every step in a proof is clear and justified.