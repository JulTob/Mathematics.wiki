# 🌍 Standard Notation

> Derived from Arabic numerals, which originated in classical India 🐘. These numbers brought clarity to counting systems and changed the world of mathematics forever.

🧮  In Standard Notation, we typically use base 10 (𓃉𓃑), which is the number system we're all most familiar with.

The digits represent quantities from zero to nine.

```Ada
0 := ◌
1 := 𓃉
2 := 𓃊
3 := 𓃋
4 := 𓃌
5 := 𓃍
6 := 𓃎
7 := 𓃏
8 := 𓃐
9 := 𓃑
```

📏 Position & Power:

Each digit’s **position** indicates a quantity of a power of 10, and together, they create large (or small) numbers by summing those powers:

La posición de un dígito representa la cantidad del exponente base de esa posición.

```Ada
1   :  Unit      (10^0)
10  :  Tens      (10^1)
100 :  Hundreds  (10^2)
1_000: Thousands (10^3)
...

```
**Grouping digits**: We typically group digits in sets of three using a separator like `.`, `,`, `_`, or `'`.

Se utiliza un separador [`.`, `,`, `_`, `'` ] para agrupar tripletes de dígitos.

**Decimal numbers**: We use another separator (usually `,` or `.`) to indicate decimals (numbers with negative powers of 10).

```Ada
1.000.000.000,50  -- One billion and fifty-hundredths.
```


# 🧑‍🔬 Scientific Notation

Scientific notation is for dealing with very large or small numbers. Instead of writing a giant string of zeros, we use powers of 10 to condense everything neatly.

The number is written as $a \times 10^b$, where $a$ is a number between 1 and 10, and $b$ is the exponent that indicates how many times to multiply or divide by 10.

> $2,300,000. = 2.3 · 10^6 = 2.3 Ⅹ6 = 2.3 ⏨6$

## 🌠 Large Number:

- $7.4 \times 10^9$ = 7,400,000,000
- This notation means the number 7.4 is multiplied by 10 raised to the power of 9.

## 🦠 Small Number:

- $7.4 \times 10^{-9}$ = 0.0000000074
- Here, $7.4$ is divided by $10^9$—shifting the decimal point 9 places to the left.

In scientific notation, the first number is greater than or equal
to 1 , but less than
10 . The second number is a power of 10 .



# 🔄 Converting Between Standard and Scientific Notation

From Scientific Notation to Standard:

### Positive exponent
Move the decimal point to the right.
    
### Negative exponent
Move the decimal point to the left.

Example:

- $4.7 \times 10^5$ → Move the decimal 5 spaces to the right → 470,000.
- $4.7 \times 10^{-5}$ → Move the decimal 5 spaces to the left → 0.000047.

From Standard to Scientific Notation: 

- Count how many places you have to move the decimal point so that there is only a number between 1 and 10 that remains. 

- The number of places is your exponent for $10$.

Example
- $320,000$ becomes $3.2 \times 10^5$.
- $0.00032$ becomes $3.2 \times 10^{-4}$.

# 🧠 Operations in Scientific Notation

### Multiplying Numbers:

When multiplying two numbers in scientific notation, multiply the coefficients and add the exponents:

$(2 × 10^4 ) (3 × 10^5 )$   
= $2 • 10^4 • 3 • 10^5$   
Keep the base 10 and add the exponents $10^{(4+5)} = 10^9$   
= $2 × 3 × 10^9$   
= $6 × 10^9$   

### Dividing Numbers:

When dividing two numbers in scientific notation, divide the coefficients and subtract the exponents:

```math
\frac{8 \times 10^9}{4 \times 10^6} = \frac{8}{4} \times 10^{9-6} = 2 \times 10^3
```

Keep the base 10 and subtract the exponents : $10^{9 - 6} = 10^3$ .


### 🔢 **Why Use Scientific Notation?**

Scientific notation is a **lifesaver** when dealing with extreme values:
- **Large scales** (e.g., the distance between planets 🌍🪐)
- **Tiny scales** (e.g., the size of atoms ⚛️)

It’s compact, efficient, and perfect for the digital age 💻, making calculations faster and cleaner while avoiding those long strings of zeros.






















