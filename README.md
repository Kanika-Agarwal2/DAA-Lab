
<div align="center">

# MODY UNIVERSITY OF SCIENCE AND TECHNOLOGY

### School of Engineering and Technology

<img width="154" height="157" alt="Mody University Logo" src="https://github.com/user-attachments/assets/11e32514-7869-4f2d-afc9-b45171b58488" />

# PYTHON PROGRAMMING LAB
## LAB RECORD

**Student Name:** Kanika Agarwal

**Enrollment Number:** 240049

**Faculty Name:** Dr. P. K. Bishnoi

**Mody University of Science and Technology**

**School of Engineering and Technology**

**Lakshmangarh, Rajasthan**

</div>

---

<a id="index"></a>

# INDEX

| S. No. | Program | Link |
|:---:|:---|:---:|
| 1 | Addition of Two Numbers | [View Program 1](#program-1-addition-of-two-numbers) |
| 2 | Largest of Three Numbers | [View Program 2](#program-2-largest-of-three-numbers) |
| 3 | Factorial of a Number | [View Program 3](#program-3-factorial-of-a-number) |
| 4 | Prime Number Check | [View Program 4](#program-4-prime-number-check) |
| 5 | Fibonacci Series | [View Program 5](#program-5-fibonacci-series) |
| 6 | Bubble Sort | [View Program 6](#program-6-bubble-sort) |
| 7 | Selection Sort | [View Program 7](#program-7-selection-sort) |
| 8 | Insertion Sort | [View Program 8](#program-8-insertion-sort) |
| 9 | Merge Sort | [View Program 9](#program-9-merge-sort) |
| 10 | Quick Sort | [View Program 10](#program-10-quick-sort) |
| 11 | Time and Memory Comparison of All Sortings | [View Program 11](#program-11-time-and-memory-comparison-of-all-sortings) |
| 12 | Linear Search | [View Program 12](#program-12-linear-search) |
| 13 | Binary Search | [View Program 13](#program-13-binary-search) |
| 14 | Time and Memory Comparison of Linear and Binary Searching | [View Program 14](#program-14-time-and-memory-comparison-of-linear-and-binary-searching) |
| 15 | Time and Memory Comparison of Different Time Complexities | [View Program 15](#program-15-time-and-memory-comparison-of-different-time-complexities) |
| 16 | Undirected Graph | [View Program 16](#program-16-undirected-graph) |
| 17 | Directed Graph | [View Program 17](#program-17-directed-graph) |
| 18 | Weighted Graph | [View Program 18](#program-18-weighted-graph) |
| 19 | Directed and Weighted Graph | [View Program 19](#program-19-directed-and-weighted-graph) |
| 20 | BFS Graph | [View Program 20](#program-20-bfs-graph) |
| 21 | DFS Graph | [View Program 21](#program-21-dfs-graph) |
| 22 | Dijkstra's Algorithm | [View Program 22](#program-22-dijkstras-algorithm) |
| 23 | Bellman-Ford Algorithm | [View Program 23](#program-23-bellman-ford-algorithm) |
| 24 | Prim's Algorithm | [View Program 24](#program-24-prims-algorithm) |
| 25 | Kruskal's Algorithm | [View Program 25](#program-25-kruskals-algorithm) |
| 26 | Floyd-Warshall Algorithm | [View Program 26](#program-26-floyd-warshall-algorithm) |
| 27 | 0/1 Knapsack Problem | [View Program 27](#program-27-01-knapsack-problem) |
| 28 | Fractional Knapsack | [View Program 28](#program-28-fractional-knapsack) |
---

## Program 1: Addition of Two Numbers

### Aim
To write a Python program to find the sum of two numbers.

### Flowgorithm Flowchart

```mermaid
flowchart TD
    A([Start]) --> B["Declare Integer a, b, total"]
    B --> C["Input a and b"]
    C --> D["total = a + b"]
    D --> E["Output total"]
    E --> F([End])
```

[⬆ Back to Index](#index)

---

## Program 2: Largest of Three Numbers

### Aim
To write a Python program to find the largest among three numbers.

### Program

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
c = int(input("Enter third number: "))

if a >= b and a >= c:
    largest = a
elif b >= a and b >= c:
    largest = b
else:
    largest = c

print("Largest number =", largest)
```

### Sample Output

```text
Enter first number: 10
Enter second number: 25
Enter third number: 15
Largest number = 25
```

[⬆ Back to Index](#index)

---

## Program 3: Factorial of a Number

### Aim
To write a Python program to calculate the factorial of a given number.

### Program

```python
n = int(input("Enter a number: "))

fact = 1

for i in range(1, n + 1):
    fact = fact * i

print("Factorial =", fact)
```

### Sample Output

```text
Enter a number: 5
Factorial = 120
```

[⬆ Back to Index](#index)

---

## Program 4: Prime Number Check

### Aim
To write a Python program to check whether a given number is prime or not.

### Program

```python
n = int(input("Enter a number: "))

prime = True

if n < 2:
    prime = False
else:
    for i in range(2, n):
        if n % i == 0:
            prime = False
            break

if prime:
    print(n, "is a Prime Number")
else:
    print(n, "is not a Prime Number")
```

### Sample Output

```text
Enter a number: 7
7 is a Prime Number
```

[⬆ Back to Index](#index)

---

## Program 5: Fibonacci Series

### Aim
To write a Python program to generate the Fibonacci series.

### Program

```python
n = int(input("Enter number of terms: "))

a = 0
b = 1

for i in range(n):
    print(a, end=" ")
    a, b = b, a + b
```

### Sample Output

```text
Enter number of terms: 7
0 1 1 2 3 5 8
```

[⬆ Back to Index](#index)

---
