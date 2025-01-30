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

Imagine you join an **underground math society** 🤓📜, and they have a **secret handshake** to recognize each other. The handshake follows these rules:

- Every member starts with an **open hand, palm up. (identity element)**. 
  * $✋ = I$
- A handshake can be one of **two actions**:
  1. **Flip**: Turn your hand (palm up ↔ palm down). 
     * 🫳 ↔ 🫴
  2. **Rotate Fingers**: Open/Close your hand, thumb out.  
     * 👍 ↔ ✋

The goal is to __understand the difference__ and explore if these operations form a mathematical structure.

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
A group needs four properties:
                                                                                                                                                                                                                                                                                             - ✅ Closure: If you perform $F$ or $R$, you stay within the four hand positions. 
- ✅ Identity Element: There must be a "do nothing" move (which is just keeping your hand still). 
- Inverse: Every action must have an undo.
  - ✅ $F$ is its own inverse: $F+F 👉 H_0 ( F+ F) =H_0​$
  - ✅ $R$ is also its own inverse: $R+R 👉 H_0 ( R+ R) =H_0​$ R(R)=H0R(R)=H0​ 
  - ✅ Associativity: If you do three moves in a row, the order grouping shouldn’t matter. This works here! 



The **challenge**:
1. What happens if you do two flips in a row? 
   ```math
   🫴  ⟝𝐹⟶  🫳  ⟝𝐹⟶  🫴   = F + F = I
   ```
   You return to the starting position
2. What happens if you do two rotations in a row?  
   ```math
   ✋  ⟝𝑅⟶  ✊  ⟝𝑅⟶  ✋   = R + R = I
   ```
   You return to the starting position too.
3. Do flips and rotations **always** return to the original position eventually?   
   Only if both Rotations and Flips are even. 
   ```math
    R^{(2n)} + F^{(2m)} = I 　　n,m ∈ℕ
   ```
4. Is there a **set of moves** that form a **group**?  





<ul>
<li><strong>Two flips bring you back to the original position</strong>:
<ul>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>F</mi><mo stretchy="false">(</mo><mi>F</mi><mo stretchy="false">(</mo><msub><mi>H</mi><mn>0</mn></msub><mo stretchy="false">)</mo><mo stretchy="false">)</mo><mo>=</mo><msub><mi>H</mi><mn>2</mn></msub></mrow><annotation encoding="application/x-tex">F(F(H_0)) = H_2</annotation></semantics></math></span>, then another <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>F</mi></mrow><annotation encoding="application/x-tex">F</annotation></semantics></math></span> brings you back to <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>H</mi><mn>0</mn></msub></mrow><annotation encoding="application/x-tex">H_0</annotation></semantics></math></span>.</li>
</ul>
</li>
<li><strong>Two rotations bring you back to the original position</strong>:
<ul>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>R</mi><mo stretchy="false">(</mo><mi>R</mi><mo stretchy="false">(</mo><msub><mi>H</mi><mn>0</mn></msub><mo stretchy="false">)</mo><mo stretchy="false">)</mo><mo>=</mo><msub><mi>H</mi><mn>1</mn></msub></mrow><annotation encoding="application/x-tex">R(R(H_0)) = H_1</annotation></semantics></math></span>, then another <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>R</mi></mrow><annotation encoding="application/x-tex">R</annotation></semantics></math></span> brings you back to <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>H</mi><mn>0</mn></msub></mrow><annotation encoding="application/x-tex">H_0</annotation></semantics></math></span>.</li>
</ul>
</li>
</ul>
<p>💡 <strong>Key Difference:</strong></p>
<ul>
<li>Flipping <strong>changes the palm</strong> orientation.</li>
<li>Rotating <strong>keeps the palm the same but switches the finger direction</strong>.</li>
</ul>
<hr>
<h3><strong>Step 3: Do These Actions Form a Group?</strong></h3>
<p>A group needs <strong>four properties</strong>:</p>
<ol>
<li><strong>Closure</strong>: If you perform <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>F</mi></mrow><annotation encoding="application/x-tex">F</annotation></semantics></math></span> or <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>R</mi></mrow><annotation encoding="application/x-tex">R</annotation></semantics></math></span>, you stay within the four hand positions. ✅</li>
<li><strong>Identity Element</strong>: There must be a "do nothing" move (which is just keeping your hand still). ✅</li>
<li><strong>Inverse</strong>: Every action must have an undo.
<ul>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>F</mi></mrow><annotation encoding="application/x-tex">F</annotation></semantics></math></span> is its own inverse: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>F</mi><mo stretchy="false">(</mo><mi>F</mi><mo stretchy="false">)</mo><mo>=</mo><msub><mi>H</mi><mn>0</mn></msub></mrow><annotation encoding="application/x-tex">F(F) = H_0</annotation></semantics></math></span> ✅</li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>R</mi></mrow><annotation encoding="application/x-tex">R</annotation></semantics></math></span> is also its own inverse: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>R</mi><mo stretchy="false">(</mo><mi>R</mi><mo stretchy="false">)</mo><mo>=</mo><msub><mi>H</mi><mn>0</mn></msub></mrow><annotation encoding="application/x-tex">R(R) = H_0</annotation></semantics></math></span> ✅</li>
</ul>
</li>
<li><strong>Associativity</strong>: If you do three moves in a row, the order grouping shouldn’t matter. This works here! ✅</li>
</ol>
<p>Yes! These <strong>handshake actions form a group</strong>, specifically a <strong>Cyclic Group of order 2 (C2)</strong>, since applying each twice brings you back to the start.</p>
<hr>
<h3><strong>Puzzle Challenge</strong></h3>
<p>Now that we know flipping and rotating form a group, here’s a <strong>fun challenge</strong>:</p>
<ol>
<li>If you alternate between <strong>flipping and rotating</strong> (F → R → F → R), what happens?</li>
<li>If you flip <strong>three</strong> times, what is the final hand position?</li>
<li>Can you create a <strong>multiplication table</strong> for these operations?</li>
</ol>
<p>Let me know what you find, and we’ll explore deeper <strong>group properties</strong> from this! 🚀💡</p></body></html>

---

## **🧩 Puzzle #2: The Rubik's Cube Move**
Now, let's take a **real-world example**: The **Rubik's Cube**. Each move of the cube (like rotating a face) is an **operation** that can be undone. 

💡 Think about it:  
1. If you do **one move**, can you undo it with another move?  
2. Can you apply a sequence of moves to return to the original state?  
3. What is the **minimum number of moves** that return the cube to its original position?

This is an example of a **Group** because:
- There's a set of moves.
- You can "combine" moves (closure).
- There's a "neutral" move (identity).
- Every move has an "undo" (inverse).



[<img 
src="https://img.youtube.com/vi/g7L_r6zw4-c/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/g7L_r6zw4-c)

[<img 
src="https://img.youtube.com/vi/QudbrUcVPxk/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/QudbrUcVPxk)

[<img 
src="https://img.youtube.com/vi/yHq_yzYZV6U/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/yHq_yzYZV6U)


[<img 
src="https://img.youtube.com/vi/TJAQNlGvfjE/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/TJAQNlGvfjE)



[<img 
src="https://img.youtube.com/vi/BwHspSCXFNM/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/BwHspSCXFNM)


[<img 
src="https://img.youtube.com/vi/TCcSZEL_3CQ/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/TCcSZEL_3CQ)

[<img 
src="https://img.youtube.com/vi/vYKdh5oQ4Zw/0.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/vYKdh5oQ4Zw)



[<img src="https://img.youtube.com/vi/ORcMsKGzW3s/0.jpg"
width = 300 align="right">](https://youtu.be/ORcMsKGzW3s)

