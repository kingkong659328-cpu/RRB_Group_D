# Day 1–2 Learning Guide: Speed Maths & Square / Cube Roots

> **Realistic Rule:** Tables **1 to 20** (plus 25) are more than enough—don't waste time memorizing 21–24! Calculation speed comes naturally from daily 15-minute practice.

---

## 1. Memorize & Practice Daily (15 mins/day)
- **Tables:** **1 to 20** (plus 25: `25, 50, 75, 100, 125, 150...`)
- **Squares:** **1 to 30**
  - $11^2=121, 12^2=144, 13^2=169, 14^2=196, 15^2=225$
  - $16^2=256, 17^2=289, 18^2=324, 19^2=361, 20^2=400$
  - $21^2=441, 22^2=484, 23^2=529, 24^2=576, 25^2=625$
  - $26^2=676, 27^2=729, 28^2=784, 29^2=841, 30^2=900$
- **Cubes:** **1 to 15**
  - $1^3=1, 2^3=8, 3^3=27, 4^3=64, 5^3=125$
  - $6^3=216, 7^3=343, 8^3=512, 9^3=729, 10^3=1000$
  - $11^3=1331, 12^3=1728, 13^3=2197, 14^3=2744, 15^3=3375$

---

## 2. Fraction-to-Percentage Table (Learn by Families — Super Easy!)
Why learn this? Later in **Percentage, Profit/Loss, and CI**, converting `%` into a fraction saves 70% of your calculation time. Just learn them in 4 small families:

- **Halving Family (just keep dividing by 2):**
  - $\frac{1}{2} = 50\%$ $\rightarrow$ $\frac{1}{4} = 25\%$ $\rightarrow$ $\frac{1}{8} = 12.5\%$ $\rightarrow$ $\frac{1}{16} = 6.25\%$
- **Thirds Family (divide by 2):**
  - $\frac{1}{3} = 33.33\%$ $\rightarrow$ $\frac{1}{6} = 16.66\%$ $\rightarrow$ $\frac{1}{12} = 8.33\%$
- **Fifths Family:**
  - $\frac{1}{5} = 20\%$ $\rightarrow$ $\frac{1}{10} = 10\%$ $\rightarrow$ $\frac{1}{20} = 5\%$
- **Special 3 (Very Useful):**
  - $\frac{1}{7} = 14.28\%$ | $\frac{1}{9} = 11.11\%$ | $\frac{1}{11} = 9.09\%$ | $\frac{1}{15} = 6.66\%$

---

## 3. Fast Multiplication & Squaring Tricks (To Learn Today)
1. **Multiply by 5, 25, 125:**
   - $\times 5 = \times 10 \div 2$ | $\times 25 = \times 100 \div 4$ | $\times 125 = \times 1000 \div 8$
   - *Example:* $48 \times 25 = 4800 \div 4 = \mathbf{1200}$.
2. **Multiply by 11:**
   - Keep first & last digit, add neighbors in between.
   - *Example:* $34 \times 11 = 3\,(3+4)\,4 = \mathbf{374}$.
3. **2-Digit $\times$ 2-Digit (Crisscross):**
   - Straight $\rightarrow$ Cross-add $\rightarrow$ Straight.
4. **Square Ending in 5:**
   - $75^2 \rightarrow 7 \times (7+1) = 56 \rightarrow \mathbf{5625}$.
5. **Squares Near 50 & Near 100:**
   - *Near 50 (base 25):* $47^2 \rightarrow 50-3 \rightarrow (25-3) \mid 3^2 = \mathbf{2209}$.
   - *Near 100:* $96^2 \rightarrow 100-4 \rightarrow (96-4) \mid 4^2 = \mathbf{9216}$.

---

## 4. Square Root & Cube Root Concepts (To Learn Today)

### A. Perfect Square Root (Last-2-Digits Trick)
- A perfect square **never** ends in `2, 3, 7, 8`.
- **Unit-digit pairs:** $1 \leftrightarrow 1,9$ | $4 \leftrightarrow 2,8$ | $5 \leftrightarrow 5$ | $6 \leftrightarrow 4,6$ | $9 \leftrightarrow 3,7$.
- *Example ($\sqrt{5776}$):* Split `57 | 76`. Ends in `6` $\rightarrow$ `4` or `6`. Nearest square $\le 57$ is $7^2=49$ (tens digit `7`). Check $7 \times 8 = 56$. Since $57 > 56$, pick the **larger** digit (`6`) $\rightarrow$ **76**.

### B. Non-Perfect Square Root (Approximation)
- Formula: $\sqrt{x \pm y} \approx \sqrt{x} \pm \frac{y}{2\sqrt{x}}$ (where $x$ is the nearest perfect square).
- *Example:* $\sqrt{29} = \sqrt{25 + 4} \approx 5 + \frac{4}{2 \times 5} = 5 + 0.4 = \mathbf{5.4}$.

### C. Decimal Square Root Trap (Very Frequent in RRB!)
- **Even decimal places:** Divide decimal places by 2. ($\sqrt{0.0009} = 0.03$, $\sqrt{0.09} = 0.3$).
- **Odd decimal places:** Cannot just halve! Add a zero to make it even, then approximate ($\sqrt{0.9} = \sqrt{0.90} \approx 0.948$, **NOT** $0.3$!).

### D. Perfect Cube Root (3-Second Trick)
- Unit-digit mapping: $1\to1, 4\to4, 5\to5, 6\to6, 9\to9, 0\to0$, and **swaps:** $2 \leftrightarrow 8$, $3 \leftrightarrow 7$.
- *Example ($\sqrt[3]{19683}$):* Split `19 | 683`. Ends in `3` $\rightarrow$ unit digit `7`. Nearest cube $\le 19$ is $2^3=8$ $\rightarrow$ tens digit `2`. Answer = **27**.

### E. Nested Square Roots & Making a Perfect Square/Cube
- **Nested roots** (solve from inside out): e.g., $\sqrt{10 + \sqrt{25 + \sqrt{108 + \sqrt{154 + \sqrt{225}}}}}$.
- **Smallest number to multiply/divide** to make a perfect square/cube: Do **prime factorization** and pair up factors (pairs of 2 for square, groups of 3 for cube)—whatever is left unpaired is your answer!
