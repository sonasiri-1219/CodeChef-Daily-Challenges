# 🚀 CodeChef Coding Journey – Python

## 🟢 Day 1 – Cooking Problem

```python
t = int(input())

for i in range(t):
    x, y, a, b = map(int, input().split())

    c = a * b
    z = x * y

    if c >= z:
        print("Yes")
    else:
        print("No")
```

---

## 🟢 Day 2 – Chef and Candies

```python
t = int(input())

for i in range(t):
    n, x = map(int, input().split())

    if x >= n:
        print(0)
    else:
        remaining = n - x
        print((remaining + 3) // 4)
```

---

## 🟢 Day 3 – Car or Bike

```python
t = int(input())

for i in range(t):
    x, y = map(int, input().split())

    if x < y:
        print("BIKE")
    elif y < x:
        print("CAR")
    else:
        print("SAME")



 Day 4 – Monopoly


💻 Python Solution

t = int(input())

for i in range(t):
    a, b, c, d = map(int, input().split())

    if a > b + c + d or b > a + c + d or c > a + b + d or d > a + b + c:
        print("YES")
    else:
        print("NO")

## 🟢 Day 5 – Count Values Greater Than or Equal to 1000

**Problem:** Given `N` numbers, count how many numbers are greater than or equal to `1000`.

### 💻 Python Solution

```python
t = int(input())

for i in range(t):
    n = int(input())
    d = list(map(int, input().split()))

    c = 0
    for i in range(n):
        if d[i] >= 1000:
            c += 1

    print(c)
```

**
DAY-6
t = int(input())

for i in range(t):
    x = int(input())

    if x <= 50:
        print("LEFT")
    else:
        print("RIGHT")**



day-7:
# cook your dish here
t = int(input())

for i in range(t):
    a, b = map(int, input().split())

    if (2 * a) > b:
        print("FIRST")
    elif (2 * a) < b:
        print("SECOND")
    else:
        print("ANY")

day-8:
#Good or Not Good
t = int(input())

for i in range(t):
    n = int(input())

    if n % 4 == 0:
        print("Good")
    else:
        print("Not Good")


Day 9 – Qualify or Not Qualify

Problem: Given the qualifying score X and the values A and B, calculate the total score using A × 1 + B × 2. If the total score is greater than or equal to X, print Qualify; otherwise, print NotQualify.

💻 Python Solution

t = int(input())

for i in range(t):
    x, a, b = map(int, input().split())

    c = a * 1 + b * 2

    if c >= x:
        print("Qualify")
    else:
        print("NotQualify")


Day 10 – Count Eligible People

# cook your dish here
t = int(input())

for i in range(t):
    count = 0
    n, x = map(int, input().split())
    age = list(map(int, input().split()))

    for a in age:
        if a >= x:
            count += 1

    print(count)


    Day 11 – Chef and Candies

    # cook your dish here
t = int(input())

for i in range(t):
    n = int(input())
    d = int(n / 4)

    if n % 4 == 0:
        print(d)
    elif n < 4:
        print(1)
    elif n > 4 or n % 4 != 0:
        print(d + 1)


 Day 12 :

**Problem: Check Whether Y Is a Multiple of X Within N**

📝 **Approach:**
- Read the number of test cases.
- Take `N`, `X`, and `Y` as input.
- Use a `while` loop to check whether `X * i == Y` for any `i` from `1` to `N`.
- Print `YES` if a match is found; otherwise, print `NO`.

💻 **Concepts Used:** Python, Loops, Conditional Statements, Basic Logic

🎯 **Learning Outcome:** Practiced using loops and conditions to solve mathematical problems efficiently.

#Python #CodeChef #ProblemSolving #100DaysOfCode

day-13:
### 🚀 CodeChef Problem Solving – Python

**Problem: Check Divisibility and Conditions**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take two integers `n` and `x`.
- Check whether `n <= x` and `x % n == 0`.
- If both conditions are true, print `YES`; otherwise, print `NO`.

💻 **Python Concepts Used:**
- `for` loop
- `if-else` statements
- Modulus operator (`%`)
- Logical operators (`and`)

🎯 **Learning Outcome:** Practiced conditional statements and divisibility checks using Python.

#Python #CodeChef #ProblemSolving #CodingPractice



day-14:

### 🚀 Python Coding Practice – Find the Maximum

**Problem:** Find the Largest Among Three Numbers

📝 **Approach:**
- Read the number of test cases `n`.
- For each test case, take three integers `a`, `b`, and `c`.
- Use Python's built-in `max()` function to find the largest number.
- Print the maximum value.

💻 **Concepts Used:**
- `for` loop
- Multiple inputs using `map()`
- Built-in `max()` function

🎯 **Learning Outcome:** Practiced handling multiple test cases and finding the largest value using Python.

#Python #CodeChef #ProblemSolving #CodingPractice


DAY-15:
### 🚀 Python Coding Practice – Sum of Maximum Values

**Problem:** Find the Maximum of Two Pairs and Calculate Their Sum

📝 **Approach:**
- Read the number of test cases `t`.
- Take four integers `a`, `b`, `c`, and `d` for each test case.
- Find the maximum of the first pair using `max(a, b)`.
- Find the maximum of the second pair using `max(c, d)`.
- Add both maximum values and print the result.

💻 **Concepts Used:**
- `for` loop
- Multiple inputs using `map()`
- Built-in `max()` function
- Arithmetic operations

🎯 **Learning Outcome:** Practiced finding maximum values from two pairs and combining them using Python.

#Python #CodeChef #ProblemSolving #CodingPractice


DAY-16:

### 🚀 CodeChef Problem Solving – Python

**Problem: Calculate the Total**

📝 **Approach:**
- Read two integers `x` and `y`.
- Calculate half of `y` using integer division (`y // 2`).
- Calculate the remaining value by subtracting `y` from `x`.
- Add both results and print the total.

💻 **Concepts Used:**
- User input
- Integer division (`//`)
- Arithmetic operations
- Variables and calculations

🎯 **Learning Outcome:** Practiced integer division and basic arithmetic operations using Python.

#Python #CodeChef #ProblemSolving #CodingPractice #Programming



DAY-17:
### 🚀 CodeChef Problem Solving – Python

**Problem: Conditional Calculation Using N and M**

📝 **Approach:**
- Read the number of test cases `T`.
- For each test case, take two integers `N` and `M`.
- If `M >= N`, print `N`.
- Otherwise, print `2 * N - M`.

💻 **Concepts Used:**
- `for` loop
- `if-else` statements
- Comparison operators (`>=`)
- Arithmetic operations

🎯 **Learning Outcome:** Practiced conditional logic and arithmetic calculations to solve programming problems efficiently.

#Python #CodeChef #ProblemSolving #CodingPractice #Programming

DAY-18

### 🚀 Python Coding Practice – Factorial Using Recursion

**Problem:** Calculate the Factorial of a Number

📝 **Approach:**
- Define a function `fact(n)` to calculate the factorial.
- Use the base case: if `n == 0` or `n == 1`, return `1`.
- Otherwise, calculate `n * fact(n-1)` using recursion.
- Read multiple test cases and print the factorial of each number.

💻 **Concepts Used:**
- Functions
- Recursion
- Base cases
- Conditional statements
- Loops

**Example:**
- Input: `5`
- Output: `120`

🎯 **Learning Outcome:** Understood how recursion works and how a function calls itself to solve a mathematical problem.

#Python #CodeChef #Recursion #Factorial #ProblemSolving #CodingPractice


DAY-19:
### 🚀 Python Coding Practice – Factorial Using Recursion

**Problem:** Calculate the Factorial of a Number

📝 **Approach:**
- Define a function `fact(n)` to calculate the factorial.
- Use the base case: if `n == 0` or `n == 1`, return `1`.
- Otherwise, calculate `n * fact(n-1)` using recursion.
- Read multiple test cases and print the factorial of each number.

💻 **Concepts Used:**
- Functions
- Recursion
- Base cases
- Conditional statements
- Loops

**Example:**
- Input: `5`
- Output: `120`

🎯 **Learning Outcome:** Understood how recursion works and how a function calls itself to solve a mathematical problem.

#Python #CodeChef #Recursion #Factorial #ProblemSolving #CodingPractice


DAY-20:

### 🚀 CodeChef Problem Solving – Python

**Problem: Calculate the Remaining Requirement**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take three integers `x`, `y`, and `z`.
- Calculate `y // x` using integer division.
- Subtract the result from `z`.
- Use `max(0, total)` to ensure the answer is never negative.
- Print the final result.

💻 **Concepts Used:**
- `for` loop
- Multiple inputs using `map()`
- Integer division (`//`)
- Built-in `max()` function
- Arithmetic operations

🎯 **Learning Outcome:** Practiced integer division, conditional calculations, and handling negative results using Python.

#Python #CodeChef #ProblemSolving #CodingPractice


DAY-21:
### 🚀 CodeChef Problem Solving – Python

**Problem: Calculate the Minimum Number of Groups**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take two integers `x` and `y`.
- Calculate the difference using `rr = y - x`.
- Divide the difference by `8` to find the number of complete groups.
- If a remainder exists, add `1` to include the extra group.
- Print the final answer.

💻 **Concepts Used:**
- `while` loop
- User input using `map()`
- Integer division and modulo (`%`)
- Conditional statements
- Basic mathematical logic

🎯 **Learning Outcome:** Practiced calculating the minimum number of groups required using division and remainder logic.

#Python #CodeChef #ProblemSolving #CodingPractice #Programming


DAY-22:

### 🚀 CodeChef Problem Solving – Python

**Problem: DNA Complement / DNA String Transformation**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, read the string length `n` and DNA string `s`.
- Initialize an empty string `res`.
- Iterate through each character in the DNA string.
- Replace each nucleotide with its complementary nucleotide:
  - `A → T`
  - `T → A`
  - `C → G`
  - `G → C`
- Print the transformed DNA string.

💻 **Concepts Used:**
- `for` loop
- String manipulation
- Conditional statements (`if`)
- Character mapping
- String concatenation

🎯 **Learning Outcome:** Practiced string traversal and character replacement using conditional statements in Python.

#Python #CodeChef #DNASequence #StringManipulation #ProblemSolving #CodingPractice


DAY-23:

### 🚀 CodeChef Problem Solving – Python

**Problem: Calculate the Maximum Number of Items**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take three integers `n`, `x`, and `k`.
- Check the following conditions:
  1. If `x > k`, print `0`.
  2. If `n * x < k`, print `n`.
  3. Otherwise, print `k // x`.
- Use conditional statements to determine the final answer.

💻 **Concepts Used:**
- `for` loop
- `if-elif-else` conditions
- Integer division (`//`)
- Comparison operators
- Mathematical logic

🎯 **Learning Outcome:** Practiced conditional problem-solving, integer division, and handling different input scenarios using Python.

#Python #CodeChef #ProblemSolving #CodingPractice #Programming

DAY-24:

### 🚀 CodeChef Problem Solving – Python

**Problem: Check Whether the Quotient Is Even or Odd**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take two integers `n` and `m`.
- Calculate the quotient using `d = n / m`.
- Check whether the quotient is divisible by 2.
- If `d % 2 == 0`, print `Yes`; otherwise, print `No`.

💻 **Concepts Used:**
- `for` loop
- User input using `map()`
- Division operator (`/`)
- Modulus operator (`%`)
- Conditional statements

🎯 **Learning Outcome:** Practiced division, modulus operations, and conditional checking using Python.
#Python #CodeChef #ProblemSolving #CodingPractice

DAY-25:
### 🚀 CodeChef Problem Solving – Python

**Problem: Find the Integer Square Root of a Number**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, read an integer `n`.
- Calculate the square root using `n ** 0.5`.
- Convert the result into an integer using `int()`.
- Print the final result.

💻 **Concepts Used:**
- `for` loop
- Mathematical operations
- Exponentiation operator (`**`)
- Type conversion using `int()`

**Example:**

Input:
```text
3
100
25
50
```

Output:
```text
10
5
7
```

🎯 **Learning Outcome:** Practiced calculating square roots and converting floating-point values into integers using Python.

#Python #CodeChef #ProblemSolving #CodingPractice

DAY-26:

### 🚀 CodeChef Problem Solving – Python

**Problem: Calculate Total Time Including Breaks**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take three integers `x`, `y`, and `z`.
- Calculate the total playing time using `x * y`.
- Calculate the number of breaks using `(x - 1) // 3`.
- Multiply the number of breaks by the break duration `z`.
- Add playing time and break time to get the total time.

💻 **Concepts Used:**
- `for` loop
- Multiple inputs using `map()`
- Integer division (`//`)
- Arithmetic operations
- Variables and calculations

**Formula:**

`Total Time = (x * y) + (((x - 1) // 3) * z)`

🎯 **Learning Outcome:** Practiced mathematical calculations, integer division, and implementing problem-solving logic using Python.

#Python #CodeChef #ProblemSolving #CodingPractice

DAY-27:
### 🚀 CodeChef Problem Solving – Python

**Problem: Find the Remaining Value**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take two integers `a` and `b`.
- Initialize `c = 21`.
- Calculate the remaining value using `res = c - (a + b)`.
- Check whether the result is between `1` and `10` (inclusive).
- If the condition is satisfied, print `res`; otherwise, print `-1`.

💻 **Concepts Used:**
- `for` loop
- Multiple inputs using `map()`
- Arithmetic operations
- Conditional statements
- Comparison operators
- Chained comparisons (`1 <= res <= 10`)

🎯 **Learning Outcome:** Practiced conditional checking, arithmetic calculations, and Python chained comparison operators.

#Python #CodeChef #ProblemSolving #CodingPractice



DAY-28:
### 🚀 CodeChef Problem Solving – Python

**Problem: Find the Minimum Number of Bags**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take `n`, `k`, and `m`.
- Calculate the maximum candies that one bag can hold:
  `k * m`
- Calculate the minimum number of bags using ceiling division:
  `(n + res - 1) // res`
- Print the required number of bags.

💻 **Concepts Used:**
- `for` loop
- Multiple inputs using `map()`
- Integer division (`//`)
- Ceiling division
- Basic mathematical logic

📌 **Formula:**

`Bags = (n + (k × m) - 1) // (k × m)`

🎯 **Learning Outcome:** Practiced ceiling division and learned how to calculate the minimum number of containers required to hold a given quantity.

#Python #CodeChef #ProblemSolving #CodingPractice #Programming

DAY-29:
### 🚀 CodeChef Problem Solving – Python

**Problem: Calculate Using Quotient and Remainder**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take two integers `x` and `y`.
- Calculate the remainder using `x % y`.
- Calculate the quotient using `x // y`.
- Add both values and print the result.

💻 **Concepts Used:**
- `for` loop
- Integer division (`//`)
- Modulus operator (`%`)
- Arithmetic operations
- Multiple test cases

**Formula:**

`Result = (x % y) + (x // y)`

**Example:**

Input:
```text
3
4 1
4 2
10 3
```

Output:
```text
4
2
4
```

🎯 **Learning Outcome:** Practiced understanding quotient and remainder operations in Python.

#Python #CodeChef #ProblemSolving #CodingPractice

DAY-30:
### 🚀 CodeChef Problem Solving – Python

**Problem: Find the Maximum Difference**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take four integers `x1`, `x2`, `y1`, and `y2`.
- Calculate the absolute differences:
  - `|x1 - y1|`
  - `|x2 - y2|`
- Use `max()` to find the larger difference.
- Print the result.

💻 **Concepts Used:**
- `for` loop
- `map()` for multiple inputs
- `abs()` for absolute difference
- `max()` to find the largest value
- Basic mathematical logic

**Formula:**

`Result = max(|x1 - y1|, |x2 - y2|)`

🎯 **Learning Outcome:** Practiced using `abs()` and `max()` together to solve distance/difference-based problems efficiently.

#Python #CodeChef #ProblemSolving #CodingPractice #Programming

Day-31:
### 🚀 CodeChef Problem Solving – Python

**Problem: Find the Quotient Using Integer Division**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take two integers `x` and `y`.
- Use the floor division operator `//` to calculate the quotient.
- Print the result.

💻 **Concepts Used:**
- `for` loop
- `map()` for multiple inputs
- Integer/Floor division (`//`)
- Basic arithmetic operations

**Formula:**

`Result = x // y`

**Example:**

For `x = 10` and `y = 3`:

`10 // 3 = 3`

🎯 **Learning Outcome:** Practiced integer division in Python and understood how to obtain the whole-number quotient from two integers.

#Python #CodeChef #ProblemSolving #CodingPractice #Programming

DAY-32:
### 🚀 CodeChef Problem Solving – Python

**Problem: Check Whether B Can Be Reached from A**

📝 **Approach:**
- Read the number of test cases `T`.
- For each test case, take `A`, `B`, `X`, and `Y`.
- If `B > A`, calculate the required increase `B - A`.
  - If it is within `X`, print `YES`.
  - Otherwise, print `NO`.
- If `B < A`, calculate the required decrease `A - B`.
  - If it is within `Y`, print `YES`.
  - Otherwise, print `NO`.
- If `A == B`, no change is needed, so print `YES`.

💻 **Concepts Used:**
- `if-elif-else`
- Comparison operators
- Absolute difference
- Multiple test cases
- Conditional problem-solving

**Logic:**

```python
if B > A:
    if B - A <= X:
        print("YES")
    else:
        print("NO")
elif B < A:
    if A - B <= Y:
        print("YES")
    else:
        print("NO")
else:
    print("YES")
```

🎯 **Learning Outcome:** Practiced handling different cases based on whether a value needs to increase, decrease, or remain unchanged.

#Python #CodeChef #ProblemSolving #CodingPractice #CompetitiveProgramming



DAY-33:
### 🚀 CodeChef Problem Solving – Python

**Problem: Check Whether W Can Be Formed**

📝 **Approach:**
- Read the number of test cases `t`.
- For each test case, take four integers `W`, `X`, `Y`, and `Z`.
- Check whether `W` is equal to:
  - Any one of `X`, `Y`, or `Z`
  - The sum of any two values: `X + Y`, `Y + Z`, or `Z + X`
  - The sum of all three values: `X + Y + Z`
- If any condition is true, print `YES`; otherwise, print `NO`.

💻 **Concepts Used:**
- `for` loop
- `if-else` conditions
- Logical OR (`or`)
- Addition
- Multiple test cases

🎯 **Learning Outcome:** Practiced checking multiple possible combinations using conditional statements and logical operators.

#Python #CodeChef #ProblemSolving #CodingPractice #CompetitiveProgramming


DAY-34:
### 🚀 CodeChef Problem Solving – Python

**Problem: Minimum Number of Changes Required**

📝 **Approach:**
- Read the number of test cases using `int(input())`.
- For each test case, take four integers `s`, `x`, `y`, and `z`.
- Calculate the remaining capacity after removing `x` and `y`:
  `n = s - x - y`
- Check the following conditions:
  1. If `n >= z`, print `0` (no changes required).
  2. Otherwise, if `s - min(x, y) >= z`, print `1` (one change required).
  3. Otherwise, print `2` (two changes required).

💻 **Concepts Used:**
- `for` loop
- Conditional statements (`if-elif-else`)
- `min()` built-in function
- Arithmetic operations
- Logical thinking

🎯 **Learning Outcome:** Practiced conditional problem-solving, remaining capacity calculations, and using the `min()` function to find an optimal solution.

#Python #CodeChef #ProblemSolving #CodingPractice #CompetitiveProgramming

DAY-35:
# Episode Duration Calculation

## Problem
Calculate the total duration of `n` episodes where:
- Odd-indexed episodes contribute `b`.
- Even-indexed episodes contribute `a + b`.

## Approach
- `n % 2` gives `1` when there is an extra odd episode.
- `n // 2` gives the number of pairs.
- Each pair contributes `a + b`.
- Combine both parts using:

```python
b * (n % 2) + (a + b) * (n // 2)
```

## Python Code

```python
t = int(input())

for i in range(t):
    n, a, b = map(int, input().split())
    print(b * (n % 2) + (a + b) * (n // 2))
```

## Concepts Used
- Integer division `//`
- Modulo `%`
- Arithmetic expressions
- For loop
- Multiple input handling

## Complexity
- **Time:** O(t)
- **Space:** O(1)

## Learning
This problem is a good example of using `//` and `%` together to handle pairs and an extra element efficiently.

DAY-36:
# Minimum Number of Coins

### Problem
Chef has unlimited coins of denominations **₹5 and ₹10**. The goal is to pay exactly `X` rupees using the minimum number of coins.

### Approach

1. Check whether `X` is divisible by `5`.
2. If `X % 5 != 0`, it is impossible to form the amount, so print `-1`.
3. Otherwise, use as many ₹10 coins as possible.
4. The minimum number of coins is calculated using:

```python
(x + 5) // 10
```

### Python Solution

```python
t = int(input())

for i in range(t):
    x = int(input())

    if x % 5 != 0:
        print(-1)
    else:
        print((x + 5) // 10)
```

### Example

For `X = 15`:

- ₹10 + ₹5
- Total coins = `2`

So the answer is `2`.

**Time Complexity:** `O(T)`  
**Space Complexity:** `O(1)`

DAY-37:
### Logic

- Calculate required groups using `n // 100`.
- If there is a remainder, add one more group.
- Subtract the available groups `x`.
- Use `max(0, ...)` so the answer cannot be negative.

```python
a = (n // 100) + (1 if n % 100 != 0 else 0)
b = max(0, a - x)
```

**Time Complexity:** O(T)  
**Space Complexity:** O(1)

DAY-37:
🚀 **Python Coding Practice – Counting Numbers in a Range**

Today, I solved a Python problem that focuses on counting elements within a given range.

**Problem:** Given a list of integers, count how many numbers fall between 10 and 60 (inclusive).

**Approach:**
- Read the number of test cases.
- Iterate through each list element.
- Check whether the element satisfies `10 <= num <= 60`.
- Increment the counter whenever the condition is true.
- Print the final count.

**Concepts Practiced:**
- Python Lists
- For Loops
- If Conditions
- Comparison Operators
- Counter Variables

**Time Complexity:** O(N) per test case.

**Space Complexity:** O(N) for storing the input list.

Small problems, consistent practice, and strong logic-building! 💻

#Python #CodingPractice #ProblemSolving #100DaysOfCode #CodeChef #Programming


DAY-38:
## Cup Finals – Python

**Problem:**  
Check whether the skill difference between two teams is less than or equal to `D`.

**Approach:**  
Calculate `abs(X - Y)`.  
- If `abs(X - Y) <= D` → print `YES`
- Otherwise → print `NO`

**Time Complexity:** `O(T)`  
**Space Complexity:** `O(1)`

**Concepts:** `abs()`, if-else, comparison operators.

DAY-39:
### Problem Explanation

Given two numbers `X` and `Y`, calculate the number of groups of 10 required for each number and print the absolute difference between them.

### Approach
- If a number is divisible by 10, use `number // 10`.
- Otherwise, add 1 to `number // 10` to account for the remaining items.
- Calculate the absolute difference using `abs()`.

### Example
For `X = 21` and `Y = 35`:
- `21` requires `3` groups.
- `35` requires `4` groups.
- Difference = `|3 - 4| = 1`

### Concepts Used
- `//` Integer Division
- `%` Modulo
- `abs()` Absolute Value
- Conditional Statements

DAY-40:
### Comparing Ratios – Python

**Problem:**  
Given Alice's values `A, B` and Bob's values `X, Y`, compare `A/B` with `X/Y`.

**Logic:**
- If `A/B == X/Y` → Print `Equal`
- If `A/B > X/Y` → Print `Alice`
- Otherwise → Print `Bob`

**Python Solution:**
```python
t = int(input())

for i in range(t):
    a, x, b, y = map(int, input().split())

    res1 = a / b
    res2 = x / y

    if res1 == res2:
        print("Equal")
    elif res1 > res2:
        print("Alice")
    else:
        print("Bob")
```

**Concepts Used:**
- Input handling
- Arithmetic operations
- Floating-point division
- Conditional statements
- Comparison operators

**Time Complexity:** `O(T)`  
**Space Complexity:** `O(1)`

DAY-41:
# Divisibility Check Using Modulo

### Problem
Given an integer `n`:
- If `n` is divisible by 4, print `n + 1`.
- Otherwise, print `n - 1`.

### Approach
1. Read the integer `n`.
2. Check `n % 4 == 0`.
3. If true, print `n + 1`.
4. Otherwise, print `n - 1`.

### Python Code

```python
n = int(input())

if n % 4 == 0:
    print(n + 1)
else:
    print(n - 1)
```

### Key Concept
- `%` (modulo) gives the remainder after division.
- If the remainder is `0`, the number is divisible by 4.

### Example

**Input:**
```text
8
```

**Output:**
```text
9
```

**Time Complexity:** `O(1)`  
**Space Complexity:** `O(1)`

DAY-42:
## 📖 Theory

The problem requires us to calculate the outcome of **two possible choices** and determine which choice produces the maximum result.

### Approach

For every test case:

1. Read the values `x` and `y`.
2. Calculate the result for the first choice.
3. Calculate the result for the second choice.
4. Compare both calculated results.
5. Print the maximum result.

### Concepts Used

- Python input and output
- Arithmetic operations
- `for` loop for multiple test cases
- `if-else` conditional statements
- Comparison operators
- Basic mathematical problem solving

### Complexity

- **Time Complexity:** `O(t)`
- **Space Complexity:** `O(1)`

This problem is useful for practicing basic **conditional logic and arithmetic calculations in Python**.

DAY-43:
## Find the Second Smallest Number

This Python program finds the **second smallest number** from the given input values.

### Approach
1. Read the number of test cases.
2. Read the numbers using `map()`.
3. Sort the numbers using `sorted()`.
4. Print the element at index `1`.

### Concepts Used
- `map()`
- `sorted()`
- List indexing
- Loops
- User input

### Code
```python
t = int(input())

for i in range(t):
    a = map(int, input().split())
    b = sorted(a)
    print(b[1])
```

**Time Complexity:** O(n log n) due to sorting.

**Space Complexity:** O(n) for the sorted list.

DAY-44:
## 🐍 Python – Score Validation

### Problem Approach
This program determines whether a candidate **passes or fails** based on the calculated score.

### Logic
1. Read `n`, `x`, and `p`.
2. Calculate the score for the required conditions.
3. Add the scores to get the final score.
4. Compare the final score with `p`.
5. If `score >= p`, print `PASS`; otherwise, print `FAIL`.

### Concepts Used
- `for` loop
- `input()` and `map()`
- Arithmetic operations
- Conditional statements (`if-else`)
- Basic problem-solving

### Complexity
- **Time:** O(T)
- **Space:** O(1)

### Sample Code
```python
for i in range(int(input())):
    n, x, p = map(int, input().split())

    a = (n - x) * -1
    b = x * 3
    c = a + b

    if c >= p:
        print("PASS")
    else:
        print("FAIL")
```
DAY-45:
## 🐍 Angle Validation using Python

### Problem
Given four angles `a, b, c, d`, check whether opposite angles form a straight angle.

### Logic
- If `a + c == 180` and `b + d == 180` → print `YES`
- Otherwise → print `NO`

### Python Code

```python
t = int(input())

for i in range(t):
    a, b, c, d = map(int, input().split())

    if a + c == 180 and b + d == 180:
        print("YES")
    else:
        print("NO")
```

### Concepts Used
- `input()`
- `map()`
- Conditional statements (`if-else`)
- Logical operator (`and`)
- Basic geometry logic

### Complexity
**Time:** O(T)  
**Space:** O(1)

DAY-46:
## Polybag Calculation 🛍️

**Problem:** Find the minimum number of polybags required when each bag holds 10 items.

**Approach:**
- Check divisibility using `%`.
- Use `//` to calculate full bags.
- Add one extra bag if items remain.

**Concepts:** Python, Loops, If-Else, Modulo, Integer Division.

**Time Complexity:** O(1) per test case.
**Space Complexity:** O(1).

DAY-47:
## Python Coding Practice 🐍

### Problem
For each test case, given an integer `n`, calculate `n × (n - 1)`.

### Example
For `n = 5`:

```text
5 × (5 - 1) = 5 × 4 = 20
```

### Key Concepts
- `for` loop
- User input
- Basic arithmetic
- Problem-solving

### Complexity
- **Time:** O(T)
- **Space:** O(1)

```python
t = int(input())

for i in range(t):
    n = int(input())
    print(n * (n - 1))
```

DAY-48:

## 🏢 Building Race – Python

### Problem
Determine whether Chef, Chefina, or both reach the ground floor first.

### Approach
The time taken is:

- Chef → `A / X`
- Chefina → `B / Y`

To avoid decimal calculations, compare using cross multiplication:

- `A * Y < B * X` → Chef
- `A * Y > B * X` → Chefina
- Otherwise → Both

### Complexity
- **Time:** O(T)
- **Space:** O(1)

### Language
🐍 Python

DAY-49:

Problem: Race Participation 🏁

Solved a CodeChef problem using Python.
Approach:
- Read Chef's two races and the rival's two races.
- Check each race Chef participates in.
- If the rival is not participating in that race, increment the count.
- Print the total number of races Chef can win.
Time Complexity: O(1) per test case
Language: Python 🐍

#CodeChef #Python #ProblemSolving #Coding #DSA

DAY-49:

**Problem: Calculate Minimum Number of Plates – Python**

**Approach:**
- Read the number of test cases.
- Calculate extra sticks using `r // 30`.
- Add extra sticks to the original number of sticks.
- Divide the total sticks by the capacity of each plate.
- Use `math.ceil()` to get the minimum number of plates required.

**Concepts Used:**
- Python loops
- Integer division (`//`)
- Mathematical operations
- `math.ceil()`

**Language:** Python 3

#Python #CodeChef #ProblemSolving #CodingPractice


DAY-50:

🚀 **CodeChef Problem Solved | Python**

Today I solved a simple mathematical problem using **integer division** in Python.

💡 **Theory:**

The expression `n // 5` gives the number of complete groups of 5 that can be formed from `n`.

Then, we subtract this value from `n`:

**Result = n − (n // 5)**

For example, if `n = 20`:

`20 // 5 = 4`

`20 − 4 = 16`

This problem helped me practice **integer division and basic mathematical logic** in Python.

💻 **Learning one problem at a time and improving my problem-solving skills!**

#Python #CodeChef #ProblemSolving #DSA #Coding #Programming #Learning


DAY-51:

🐍 **Python Coding Practice – Small Factorial**

Today I solved the **Small Factorial** problem using Python.

💡 **Approach:**
- Take the number of test cases `t`.
- For each number `n`, initialize `f = 1`.
- Use a loop from `1` to `n`.
- Multiply each value with `f` to calculate the factorial.
- Print the result.

📌 **Example:**
`4! = 4 × 3 × 2 × 1 = 24`

`5! = 5 × 4 × 3 × 2 × 1 = 120`

⏱️ **Time Complexity:** O(n) per test case  
💾 **Space Complexity:** O(1)

#Python #Coding #Programming #ProblemSolving #CodeChef #CodingPractice #100DaysOfCode


DAY-52:

## Theory

The first day is Monday, so the first Tuesday occurs on **Day 2**.

After that, Tuesday repeats every **7 days**:

`2, 9, 16, 23, ...`

Therefore, we need to count how many numbers in this sequence are less than or equal to `N`.

The formula is:

`(N + 5) // 7`

Here, `5` is obtained from:

`7 - 2 = 5`

where `7` represents the number of days in a week and `2` represents the first Tuesday.

**Concepts:** Pattern recognition, integer division, mathematical logic, and basic problem solving.


DAY-53:

🏏 **Day – Python Coding Practice**

Today, I solved a cricket-based problem using Python.

**Concepts Learned:**
- Taking multiple inputs using `map()` and `split()`
- Calculating remaining overs and balls
- Applying arithmetic operations
- Using `if-else` conditions to make decisions

**Approach:**
Calculated the remaining balls and the maximum possible runs. Then compared the required runs with the achievable runs to determine the result.

💡 This problem helped me improve my logical thinking and conditional programming skills.

#Python #CodingPractice #ProblemSolving #100DaysOfCode #CodeChef #PythonProgramming #LearningEveryday



DAY-54:


### Problem: Compare Two Numbers

**Python Solution**

This program compares two integers and prints the appropriate comparison operator.

**Logic:**
- If `a < b`, print `<`.
- If `a > b`, print `>`.
- If both numbers are equal, print `=`.

**Concepts Used:**
- Conditional Statements (`if`, `elif`, `else`)
- Comparison Operators
- Loops
- User Input and Output

**Learning:** Practiced conditional logic and comparison operators in Python through problem-solving on CodeChef.

#Python #CodeChef #CodingPractice #ProblemSolving #100DaysOfCode


DAY-55:

## CodeChef – Mutated Minions 🧬

**Problem:** Mutated Minions

**Approach:**
- Read the number of test cases.
- Take `N` (number of minions) and `K` (value added during mutation).
- Iterate through each minion's initial characteristic value.
- Add `K` to the value and check whether the result is divisible by 7 using the modulo operator (`%`).
- Increment the counter whenever the condition is satisfied.
- Print the total number of mutated minions.

**Python Concepts Used:**
- Loops
- Lists
- Conditional statements
- Modulo operator (`%`)

**Time Complexity:** O(N) per test case  
**Space Complexity:** O(N)

#Python #CodeChef #ProblemSolving #CodingPractice

DAY-56:

### 🚀 CodeChef – Reach Fast

**Problem:** Reach Fast

**Approach:**
- Calculate the absolute difference between Chef's and Chefina's coordinates using `abs(a-b)`.
- Since Chef can move at most `K` units in one step, calculate the minimum number of steps using ceiling division.
- Use the formula `(d + k - 1) // k` to get the result.

**Key Concepts:** Python, Absolute Difference, Integer Division, Mathematics.

**Time Complexity:** O(1) per test case  
**Space Complexity:** O(1)

#CodeChef #Python #CodingPractice #ProblemSolving #100DaysOfCode



DAY-57:

### Day – CodeChef Problem: Single-use Attack 🐍

**Problem:** Find the minimum number of attacks required to defeat a boss using normal and special attacks.

**Approach:**
- Use the special attack first because it deals more damage.
- Calculate the remaining health using `H - Y`.
- Find the number of normal attacks using ceiling division.
- Add 1 for the special attack.

**Python Concept:** Integer Division (`//`), Arithmetic Operations, Greedy Approach.

**Time Complexity:** O(T)  
**Space Complexity:** O(1)

Continuing my problem-solving journey with CodeChef! 🚀

#Python #CodeChef #ProblemSolving #100DaysOfCode



DAY-58:

## Get Lowest Free – CodeChef

**Problem:** Get Lowest Free

**Approach:**
- Read the number of test cases.
- For each test case, take the prices of three items: `A`, `B`, and `C`.
- Calculate the total price of all three items.
- Find the minimum price using Python's `min()` function.
- Subtract the minimum price because the cheapest item is free.
- Print the final amount.

**Python Concept Used:**
- `min()` function
- Arithmetic operations
- Loops
- Conditional-free problem solving

**Time Complexity:** O(1) per test case  
**Space Complexity:** O(1)

Another CodeChef problem solved! 🚀

#Python #CodeChef #ProblemSolving #CodingPractice


DAY-59:

# CodeChef – Minimum Number of Flips

### Problem
Given an array containing only `1` and `-1`, find the minimum number of operations required to make the sum of the array equal to zero.

In one operation, we can flip the sign of any element.

### Approach
1. Read the number of test cases.
2. Check whether the array length `N` is odd or even.
3. If `N` is odd, print `-1` because a zero sum is impossible.
4. Otherwise, count the number of `1`s.
5. Calculate the minimum flips using:

   `abs(N - 2 * count) // 2`

### Python Solution
```python
t = int(input())

for i in range(t):
    n = int(input())
    a = list(map(int, input().split()))

    if n % 2 != 0:
        print(-1)
    else:
        count = a.count(1)
        res = abs(n - 2 * count) // 2
        print(res)
```

### Complexity Analysis
- Time Complexity: O(N) per test case.
- Space Complexity: O(N) for storing the array.

### Key Learning
Practiced array counting, conditional statements, mathematical formulas, and Python list methods.

#Python #CodeChef #ProblemSolving #100DaysOfCode

DAY-60:

## Python Coding Challenge – Division and Calculation

Solved another Python problem on CodeChef! 🚀

### Approach:
- Read the number of test cases.
- Take three integers: `a`, `b`, and `c`.
- Use a `while` loop to repeatedly divide `a` by 2 until it becomes zero.
- Count the number of divisions.
- Calculate the final result using the given formula:
  `k = f * b + (f - 1) * c`
- Print the result for each test case.

### Concepts Used:
- Python loops (`while`)
- Integer division (`//`)
- Arithmetic operations
- Problem-solving and logical thinking

Continuing to improve my Python programming skills through daily coding practice!

#Python #CodeChef #CodingPractice #ProblemSolving


DAY-61:

## 🏆 CodeChef Problem – Alice vs Bob

**Language:** Python 🐍

### 💡 Approach:
- Read the six scores for Alice and Bob.
- Separate the scores into two lists.
- Sort both lists in ascending order.
- Calculate the sum of the two highest scores for each player.
- Compare the sums to determine the winner.

### 💻 Concepts Used:
- Python Lists
- List Slicing
- Sorting
- Conditional Statements

### 🎯 Outcome:
Successfully solved the problem using Python by comparing the top two scores of both players.

#CodeChef #Python #ProblemSolving #100DaysOfCode #CodingPractice


DAY-62:

## 🏆 CodeChef Problem: The Lead Game

**Language:** Python 🐍

### 💡 Approach
- Read the number of rounds.
- Maintain the cumulative scores of Player 1 and Player 2.
- After each round, calculate the score difference.
- Track the maximum lead achieved by each player.
- At the end, print the winner and their maximum lead.

### 🧠 Concepts Used
- For Loop
- Conditional Statements
- Cumulative Sum
- `max()` Function
- Score Comparison

### 💻 Key Learning
Practiced tracking cumulative scores and finding the maximum lead to determine the winner.

#CodeChef #Python #100DaysOfCode #ProblemSolving #CodingPractice

DAY-63:

### CodeChef Problem: Degree of Polynomial

**Problem:** Find the degree of a polynomial.

**Approach:**
- Read the number of test cases.
- For each test case, read the number of terms and their coefficients.
- Traverse the coefficient list from right to left.
- Find the first non-zero coefficient.
- Print its index, which represents the highest power of the variable `x`.

**Python Concepts Used:**
- Lists
- Loops
- Conditional statements
- Reverse traversal
- `break` statement

**Time Complexity:** O(N) per test case  
**Space Complexity:** O(N)

**Key Learning:** Learned how to use reverse traversal to find the highest power with a non-zero coefficient efficiently.

#CodeChef #Python #100DaysOfCode #ProblemSolving #CodingPractice


DAY-64:

# CodeChef – START38 and LTIME108

**Problem:** START38 and LTIME108

**Description:**

Solved a CodeChef problem that involves counting the occurrences of two specific contest codes in a given list.

**Approach:**
- Read the number of test cases.
- For each test case, take the input array.
- Count the occurrences of `START38` and `LTIME108` separately.
- Print both counts.

**Python Concepts Used:**
- Loops (`for`)
- Conditional statements (`if-elif`)
- Lists
- Counting occurrences
- Input/Output operations

**Time Complexity:** O(N) per test case.

**Space Complexity:** O(N) for storing the input array.

Continuously practicing Python programming and improving problem-solving skills through CodeChef!

#CodeChef #Python #ProblemSolving #100DaysOfCode


DAY-65:
Title: Prime Number Check – Python | CodeChef

Description:

Solved a Prime Number problem using Python as part of my CodeChef problem-solving practice! 🐍

Approach:
- Read the number of test cases.
- Iterate from 1 to N and count the factors.
- If the number has exactly 2 factors, it is a prime number.
- Otherwise, it is not a prime number.
Concepts Used:
- Python loops (for)
- Conditional statements (if-else)
- Modulus operator (%)
- Prime number logic
Time Complexity: O(N) per test case.

Space Complexity: O(1).

#Python #CodeChef #PrimeNumber #ProblemSolving #100DaysOfCodes


DAY-66:

## CodeChef Problem – Minimum Months (Python)

**Approach:**
- Compare `x` and `y`.
- If `x >= y`, print `0`.
- Otherwise, calculate the required months using integer division.
- If `y` is exactly divisible by `x`, subtract 1.

**Concepts Used:**
- Python
- Conditional Statements
- Integer Division
- Modulus Operator
- Loops

DAY-67:

## Python Coding Practice – Multiply by 10

**Problem:** Given an integer `x`, calculate and print its value multiplied by 10 for each test case.

**Python Concepts Used:**
- While Loop
- User Input
- Arithmetic Operations

**Code:**
```python
t = int(input())

while t > 0:
    x = int(input())
    t -= 1
    d = x * 10
    print(d)
```

**Logic:**
1. Read the number of test cases.
2. Get the integer `x` for each test case.
3. Multiply `x` by 10.
4. Print the result.

Continuing my Python problem-solving journey with CodeChef! 🚀

#Python #CodeChef #CodingPractice
**Language:** Python 3

Continuing my CodeChef problem-solving journey and improving my logical thinking and coding skills every day!

#CodeChef #Python #ProblemSolving #CodingPractice


DAY-68:

## CodeChef – Find the Second Largest Element

### Problem Approach
Solved a Python problem to find the second-largest element in a list.

### Python Concepts Used
- List
- `map()` function
- `sort()` method
- Negative indexing

### Code
```python
for T in range(int(input())):
    a = list(map(int, input().split()))
    a.sort()
    print(a[-2])
```

### Explanation
1. Read the number of test cases.
2. Take the list of integers as input.
3. Sort the list in ascending order.
4. Print `a[-2]`, which gives the second-last element (second-largest).

### Learning Outcome
Practiced list sorting and negative indexing in Python while improving problem-solving skills.

#Python #CodeChef #ProblemSolving #CodingPractice

DAY-69:
### 🐍 CodeChef Problem Solving – Python

**Today's Coding Challenge! 🚀**

Solved another CodeChef problem using Python.

**Logic:**
- Calculate the total amount using `x * 5 + y * 10`.
- Divide the total amount by `z` using integer division (`//`).
- Print the final result for each test case.

**Python Concepts Used:**
- Loops (`while`)
- Multiple variable input
- Arithmetic operations
- Integer division

💻 Practicing consistently to improve my problem-solving and Python programming skills.

#Python #CodeChef #ProblemSolving #100DaysOfCode #CodingJourney


DAY-70:

### 🐍 CodeChef – Modulo Operation

**Problem:** Find the Remainder

**Python Solution:**
```python
t = int(input())
for i in range(t):
    a, b = map(int, input().split())
    res = a % b
    print(res)
```

**Concepts Used:**
- Python Loops
- Modulo (`%`) Operator
- Input/Output Operations

**Learning:** Practiced using the modulo operator to find the remainder after division.

#Python #CodeChef #CodingPractice #ProblemSolving #100DaysOfCode


DAY-71:

**Day  – CodeChef Problem Solving | Python 🐍**

Solved a CodeChef problem based on conditional statements and arithmetic calculations.

**Approach:**
- If chocolates sold (Y) are less than or equal to the daily goal (X), earnings = Y.
- If Y exceeds X, earnings = X + 2 × (Y - X).

**Concepts Used:**
- If-else conditions
- Arithmetic operations
- Loops
- Basic problem-solving

Continuing my journey of improving Python programming and logical thinking through daily coding practice! 🚀

#Python #CodeChef #ProblemSolving #CodingJourney


DAY-72:

### Check Whether Three Numbers Are Distinct

**Problem:** Given three numbers A, B, and C, check whether all three are different.

**Logic:**
- If any two numbers are equal, print `NO`.
- If all three are different, print `YES`.

**Concepts:** Python If-Else, Comparison Operators, Logical OR.

#Python #CodeChef #ProblemSolving


DAY-73:

Title: Sum of Digits – Python | CodeChef

Description:

Solved a beginner-friendly Python problem on CodeChef! 🐍

This solution calculates the sum of all digits in a given number using a loop and string conversion.

Concepts Used:
- Python loops
- String conversion
- Type casting
- Basic arithmetic
#Python #CodeChef #CodingPractice #ProblemSolving


DAY-74:

### CodeChef – Favourite Numbers 🐍

Solved the **Favourite Numbers** problem using Python.

**Concepts Used:**
- Conditional Statements (`if-elif-else`)
- Modulo Operator (`%`)
- Logical Operators (`and`)

**Logic:**
- Alice: Even number and multiple of 7.
- Bob: Odd number and multiple of 9.
- Charlie: Neither condition is satisfied.

#Python #CodeChef #ProblemSolving #CodingPractice


DAY-75:

♟️ **Day of Python Coding Practice | CodeChef – World Chess Championship**

Today, I solved the **World Chess Championship** problem on CodeChef using Python.

The challenge was to calculate the scores of Carlsen and Chef based on the results of 14 chess games and determine the prize money Carlsen receives.

💡 **What I learned:**
- Iterating through strings using loops.
- Using conditional statements to identify game results.
- Calculating scores based on different outcomes (Win, Loss, and Draw).
- Comparing scores to determine the winner.
- Applying logical thinking to solve programming problems.

🛠️ **Technologies Used:** Python

Every coding challenge helps me strengthen my programming fundamentals, improve logical thinking, and become a better problem solver.

Continuing my coding journey, one problem at a time! 🚀

#CodeChef #PythonProgramming #CodingJourney #ProblemSolving #Programming #100DaysOfCode #ContinuousLearning #Python


DAY-76:

## 🐍 CodeChef – DDMM or MMDD | Python

**Problem:** DDMM or MMDD

**Concepts Used:**
- String Splitting
- Type Conversion
- Conditional Statements (`if-elif-else`)

**Approach:**
The solution checks whether the first or second number in the given date is greater than 12.

- If the first number is greater than 12 → `DD/MM/YYYY`
- If the second number is greater than 12 → `MM/DD/YYYY`
- Otherwise → `BOTH`

**Time Complexity:** O(1) per test case  
**Space Complexity:** O(1)

Another day, another problem solved! 🚀

#Python #CodeChef #CodingPractice #ProblemSolving


DAY-77:

Solved the Find Largest Odd Substring problem using Python.

Approach:
- Traverse the given number string from right to left.
- Check each digit to identify the last odd digit.
- Return the substring from the beginning up to that odd digit.
- If no odd digit exists, return -1.
Python Concepts Used:
- String slicing
- For loop
- Conditional statements
- Integer conversion
Time Complexity: O(n)

Space Complexity: O(n) for the returned substring.


DAY-78:

### Python String Formatting – Capitalize Words

**Problem:** Convert each word in a sentence into the required capitalization format while keeping words that are already fully uppercase unchanged.

**Python Concepts Used:**
- `split()` – Splits a sentence into individual words.
- `isupper()` – Checks whether a word contains uppercase alphabetic characters.
- `capitalize()` – Converts the first character to uppercase and the remaining characters to lowercase.
- `append()` – Adds elements to a list.
- `*ans` – Unpacks the list elements while printing.

**Approach:**
1. Read the number of test cases.
2. Split the input sentence into words.
3. Check each word using `isupper()`.
4. Keep uppercase words unchanged.
5. Capitalize the remaining words.
6. Print the resulting sentence.

**Learning:** Practised Python string methods, list operations, loops, and list unpacking.

#Python #CodingPractice #CodeChef #Programming


DAY-79:

# Search an Element in an Array | Python

**Problem:** Check whether a given element `X` is present in an array `A`.

**Approach:**
- Used Python's `in` operator to search for the element.
- If the element exists, return `"YES"`.
- Otherwise, return `"NO"`.

**Concepts Covered:**
- Python Lists
- Membership Operators
- Conditional Statements
- Time Complexity: O(N)

**Language:** Python 🐍

#Python #CodingPractice #ProblemSolving


DAY-80:

### Find Maximum in an Array – Python 🐍

**Problem:** Given an array of N integers representing mountain heights, find the height of the tallest mountain.

**Approach:**
- Read the number of test cases.
- Take the array elements as input.
- Use Python's built-in `max()` function to find the largest element.
- Print the maximum value.

**Time Complexity:** O(N)

**Space Complexity:** O(N)

**Concepts Learned:** Arrays, loops, list operations, and maximum element searching.

#Python #CodeChef #ProblemSolving #100DaysOfCode


DAY-81:

Title: Find the Sum of the Two Largest Distinct Elements in an Array | Python

Problem Approach:
- Read the number of test cases.
- Take the array elements as input.
- Use a set() to remove duplicate elements.
- Convert the set into a list and sort it.
- Add the two largest distinct elements and print the result.
Python Concepts Used:
- Lists
- Sets
- Sorting
- Loops
- Array manipulation
Learning: Practiced removing duplicates and finding the two largest distinct elements using Python.

#Python #CodeChef #CodingPractice #ProblemSolving #100DaysOfCode


DAY-82:

MIN To MAX – Python Solution

Solved the MIN To MAX problem using Python.

Approach:
- Find the minimum element in the array using min().
- Iterate through the array.
- Count the elements greater than the minimum value.
- Return the count as the minimum number of operations required.
Time Complexity: O(N)
Space Complexity: O(1)

#Python #CodingPractice #ProblemSolving #CodeChef #100DaysOfCode
