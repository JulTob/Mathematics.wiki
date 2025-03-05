# 🏵 **Exponents**
## The Magic of Scaling

[<img 
src="https://img.youtube.com/vi/K_TD9GuP9uQ/maxresdefault.jpg"
alt="Maths" 
width = 300
align="right">](https://youtu.be/K_TD9GuP9uQ)

🦠 Exponentiation governs from population growth to how fast computers process data.

🧫 Imagine microbia in a Petri dish. If $\( x \)$ represents the **amount of germs** inside, then raising it to the power $\( n \)$ means **every one germ creates $n$ new germs. It scales its contents by its own size, over and over**.

⚗️ This is how exponentiation leads to *rapid growth*.
```mermaid
flowchart TD
    A@{ shape: cyl, label: "🦠" }
    B@{ shape: cyl, label: "🦠" }
    C@{ shape: cyl, label: "🦠" }
    D@{ shape: cyl, label: "🦠" }
    B2@{ shape: cyl, label: "🦠🦠🦠" }
    C2@{ shape: cyl, label: "🦠🦠🦠" }
    D2@{ shape: cyl, label: "🦠🦠🦠" }
    A-->B --> B2
    A-->C --> C2
    A-->D --> D2
    classDef Petry fill:#135,stroke:#4AF,stroke-width:2px;
    classDef Petry2 fill:#044,stroke:#4FF,stroke-width:2px;
    class A,B,C,D Petry;
    class B2,C2,D2 Petry2;
```


### 🔰 **What is an Exponent?**

⚜️ At its simplest, it’s a shortcut for repeated multiplication. An **EXPONENT** is the number of times the **BASE NUMBER** is multiplied by itself.

⚜️ When talking $natural$ exponents, think of it like a **multiplier on repeat**, the base number just keeps getting stacked!

```math 
\color{#E9190F}4^3 = 4·4·4
```

📕 4 is the base number. The raised small number 3 to the
right of the base number indicates the number of times
the base number is multiplied by itself.

$\color{#FF0F80}4^3 = 4 ⨯ 4 ⨯ 4 = 64$   
> $\color{#FF0F80}4^3$ is read “four to the third power.”


### 🔍 **Invisible Exponents**


If a base doesn’t show an exponent, it secretly has an “invisible” **exponent of 1**:  
$\color{#E9190F} x = x^1$


Any base raised to the power of **0** equals **1**:  
$\color{#FE4E00} x^0 = 1$


### 🔍 **Handling Negative Numbers with Exponents**

Be careful when calculating negative numbers with exponents.

Parentheses can make all the difference.

> $\color{#FFAE03}-3^2 = −(3^2) = −(3 ⨯ 3) = −9$  
 VS.   
$\color{#FFAE03}(−3)^2 = (−3) ⨯ (−3) = 9$

In the first example, only **3** is raised to the second power, but in the second example, **-3** is raised as a whole due to the parentheses.

### 🔍 **Simplifying Expressions with Exponents**


You can simplify expressions with more than one exponent by combining the exponents.

When combining exponents, the base must be the same. Here are the rules:

#### Multiplying Exponents:
$\color{#FE4E00}x^a ⨯ x^b = x^{a+b}$     
$\color{#FE4E00}x^a  x^b = x ^{(a+b)}$     

#### Dividing Exponents:
$\color{#FE4E00} x^a \div x^b = x^{a-b}$   
$\color{#FE4E00}x^a ÷ x^b = x^{(a-b)}$    

#### Power of a Power:
When there is an exponent inside parentheses and another outside the parentheses, this is called a **POWER OF A POWER**. A power of a power can be simplified by multiplying the exponents. It looks like this:


$\color{#E9190F}{(v^a )}^b = v^{(a ⨯ b)}$

### 🔍 **Negative Exponents**

A **negative exponent** simply flips the number into a reciprocal. Think of it like flipping the fraction upside down.


$\color{#FF0F80}x^{-m} = \frac{1}{x^{m}} = ẍ^{-m}$

- Move a negative exponent from **numerator** to **denominator**:
  $\color{#FF0F80} x^{-m} = \frac{1}{x^m}$

- Or move it from **denominator** to **numerator**:
  $\color{#FF0F80} \frac{1}{x^{-m}} = x^m$





## 🧑‍🔬 **Exponential Notations**:
When working with exponents, keep the following in mind:

For any real number $a$ and natural number $n$, the exponent tells us to multiply $a$ by itself $n$ times:

𝑎∈ℝ,𝚗∈ℕ
```math
\color{#FFAE03}
a^n = \underbrace{ a·a...a} _{n-factores}
```

With $a$ being the ___base___ and $n$ the ___exponent___.

This means the number scales itself based on its **own size**. The higher the exponent, the more the number **self-multiplies**!

### Key Rules:
- **Multiplying with Exponents**:
```math
\color{#E67F0D}
a^n · a^m = \underbrace{ a·a...a} _{n-factores} ⨯ \underbrace{ a·a...a} _{m-factores} = \underbrace{ a·a...a} _{n+m-factores} = a^{n+m}
```
```math
\color{#FE4E00}
\frac{a^n}{a^m} = a^{n-m}
```

- **Zero Exponent**:
  Any base to the power of 0 equals 1:
  ```math
  \color{#FE4E00}
  a^0 = 1
  ```
- **Negative Exponent**:
  A negative exponent is just the reciprocal:

  ```math
  \color{#E9190F}
  a^{-n} = ä^{n} = \frac{1}{a^n}
  ```

- **Power of a Power**:
  Multiply the exponents:
  ```math
  \color{#FF0F80}
  (a^{n})^m = a^{n⨯m} 
  ```

- **Multiplying Exponents in Products**:
  Each factor inside the parentheses gets raised to the exponent:
  ```math
  \color{#FFAE03}
  (ab)^{n} = a^n·b^n 
  ```

- **Dividing Exponents in Fractions**:
  Both the numerator and the denominator get raised to the power:
  ```math
  \color{#FF0F80}
  \left(\frac{x}{y}\right)^n = \frac{x^n}{y^n}
  ```



## 🏵 **Scientific Notation**

When numbers get **too big** or **too small**, we use **scientific notation** to make them more manageable. Scientific notation expresses numbers as a product of a number between **1 and 10**, and a power of 10.

⚜️ We sometimes use _Scientific Notation_ for very large (or very small) numbers. They are expressed as a product of a number between 1 and 10 and a power of 10. This is, we use a small number followed by the **Order** of the quantity. expressed as a product of a number between 1 and 10 and a power of 10. This means: what is the power of ten we are working over? 
```math
\color{#E67F1E}
aEⅩb ⟺ a·⏨b
```

```math
\color{#E67F0D}
𝚛 = d·⏨E \; \; \; \; \; d∈[1,10), E∈ℤ
```
For example
```math
\begin{matrix}
1EⅩ1 = 1 \\
2EⅩ3 = 20 \\
3EⅩ4 = 3000 \\
5EⅩ-6 = 0.000005 \\
\end{matrix}
```
```math
3·10^9 = 3.000.000.000
```







## 🏵 **Radicals**

Radicals, or **roots**, are another way to express exponents:

- The **nth root** of $a$ is the number $b$ such that $b^n = a$.
  ```math
  \color{#FE4E00}
  \sqrt[n]{a} = b \quad \text{if and only if} \, b^n = a
  ```

- Radicals can also be written as fractional exponents:
  ```math
  \color{#E9190F}
  \sqrt[n]{a} = a^{1/n}
  ```

```math
\color{#FE4E00}
ⁿ√a = b  \; ⟺ \; bⁿ=a
```
```math
\color{#E9190F}
ⁿ√a = a^{1/n} 
```

# 🏵 Exponents' Rules


```math
\color{#FF0F80}
 x^{m} \cdot x^{n}=x^{m+n}
```

```math
\color{#FFAE03}
\frac{x^{m}}{x^{n}} =x^{m-n}
```

```math
\color{#E67F0D}
{(x^{m})}^{n} =x^{m\cdot n}
```

```math
\color{#FE4E00}
{x}^{-n} = ẍ^{n} = \frac{1}{{x}^{n}}

```

```math
\color{#E9190F}
{(xy)}^{n} = x^{n}y^{n}

```

```math
\color{#FF0F80}
{(\frac{x}{y})}^{n} = \frac {x^{n}}{y^{n}}
```

```math
\color{#E9190F}
\sqrt[n]{x} = x^{\frac{1}{n}}
```



### 📈 **Visualizing Exponential Growth**

Exponential growth can be visualized with a quick chart. Here's what happens when you square numbers from 1 to 15:

```mermaid
---
config:
    xyChart:

        height: 500
    themeVariables:
        xyChart:
            titleColor: "#000000"
            backgroundColor: "#eeeeee"
            xAxisLineColor: "#000000"
            yAxisLineColor: "#000000"
            xAxisLabelColor: "#000000"
            yAxisLabelColor: "#000000"
            xAxisTickColor: "#000000"
            yAxisTickColor: "#000000"

---
xychart-beta
    title "Exponential Growth"
    x-axis "x" [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 ]
 y-axis "y" 0 --> 225
    line [0, 1, 4, 9, 16, 25, 36, 49, 64, 81, 100, 121, 144, 169, 196, 225 ]
```


***

## **Interpreting Exponential Growth**
Now, what happens when we use **a fixed number raised to a variable exponent**?

Take, for example:

$$
2^x
$$

This means the number **2 multiplies itself x times**.

### **Real-World Interpretation**
Exponentiation like $\( 2^x \)$ is **everywhere** in nature and technology:
- **Doubling Growth:** If something **doubles** every unit of $\( x \)$, how much will exist after $\( x \)$ steps?
  - Example: If a bacteria population **doubles every hour**, the number of bacteria after $\( x \)$ hours is $\( 2^x \)$.
- **Computing Power:** The speed of computers often follows exponential trends. The number of transistors in computer chips has doubled approximately every 18 months (Moore's Law), following a pattern like:
```math
  N_{\text{transistors}} \approx 2^t
```

  where $\( t \)$ is time.

- **Sound and Decibels:** The way we measure sound intensity follows an exponential scale. If one sound is 10 times stronger than another, it means it has an exponent of 10 in its intensity.

---

## **Special Cases of Exponents**
Here are some important exponentiation rules:

| Rule | Explanation | Example |
|------|------------|---------|
| $\( x^0 = 1 \)$ | Any number raised to the power of 0 is 1. | $\( 5^0 = 1 \)$ |
| $\( x^1 = x \)$ | Any number raised to the power of 1 is itself. | $\( 7^1 = 7 \)$ |
| $\( x^{-n} = \frac{1}{x^n} \)$ | A negative exponent means "take the reciprocal." | $\( 2^{-3} = \frac{1}{2^3} = \frac{1}{8} \)$ |
| $\( x^{\frac{1}{n}} = \sqrt[n]{x} \)$ | A fractional exponent represents a root. | $\( 9^{\frac{1}{2}} = \sqrt{9} = 3 \)$ |

---

## **Conclusion**
Exponents are **multiplication on steroids**. They allow numbers to grow (or shrink) at an astonishing rate, which is why they're used to model natural growth, physics, finance, and even digital data processing.
