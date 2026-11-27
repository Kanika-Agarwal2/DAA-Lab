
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

### Flowgorithm Flowchart

```mermaid
flowchart TD
    A([Start]) --> B["Declare Integer a, b, c, largest"]
    B --> C["Input a, b, and c"]
    C --> D{"a >= b and a >= c?"}
    D -->|Yes| E["largest = a"]
    D -->|No| F{"b >= c?"}
    F -->|Yes| G["largest = b"]
    F -->|No| H["largest = c"]
    E --> I["Output largest"]
    G --> I
    H --> I
    I --> J([End])
```

[⬆ Back to Index](#index)

---

## Program 3: Factorial of a Number

### Aim
To write a Python program to calculate the factorial of a given number.

### Flowgorithm Flowchart

```mermaid
flowchart TD
    A([Start]) --> B["Declare Integer n, fact, i"]
    B --> C["Input n"]
    C --> D{"n < 0?"}
    D -->|Yes| E["Output: Factorial is undefined"]
    D -->|No| F["Set fact = 1 and i = 1"]
    F --> G{"i <= n?"}
    G -->|Yes| H["fact = fact * i"]
    H --> I["i = i + 1"]
    I --> G
    G -->|No| J["Output fact"]
    E --> K([End])
    J --> K
```

[⬆ Back to Index](#index)

---

## Program 4: Prime Number Check

### Aim
To write a Python program to check whether a given number is prime or not.

### Flowgorithm Flowchart

```mermaid
flowchart TD
    A([Start]) --> B["Declare Integer n, i and Boolean isPrime"]
    B --> C["Input n"]
    C --> D["Set isPrime = (n >= 2) and i = 2"]
    D --> E{"isPrime and i < n?"}
    E -->|Yes| F{"n mod i = 0?"}
    F -->|Yes| G["isPrime = False"]
    G --> E
    F -->|No| H["i = i + 1"]
    H --> E
    E -->|No| I{"isPrime?"}
    I -->|Yes| J["Output: Prime Number"]
    I -->|No| K["Output: Not a Prime Number"]
    J --> L([End])
    K --> L
```

[⬆ Back to Index](#index)

---

## Program 5: Fibonacci Series

### Aim
To write a Python program to generate the Fibonacci series.

### Flowgorithm Flowchart

```mermaid
flowchart TD
    A([Start]) --> B["Declare Integer n, a, b, nextTerm, i"]
    B --> C["Input n"]
    C --> D["Set a = 0, b = 1, and i = 1"]
    D --> E{"i <= n?"}
    E -->|Yes| F["Output a"]
    F --> G["nextTerm = a + b"]
    G --> H["Set a = b, then b = nextTerm"]
    H --> I["i = i + 1"]
    I --> E
    E -->|No| J([End])
```

[⬆ Back to Index](#index)

---

---

## Program 6: Bubble Sort

### Aim

To write a Python program to sort a list by repeatedly swapping adjacent elements that are out of order.

### Program

```python
def bubble_sort(values):
    for end in range(len(values) - 1, 0, -1):
        swapped = False
        for i in range(end):
            if values[i] > values[i + 1]:
                values[i], values[i + 1] = values[i + 1], values[i]
                swapped = True
        if not swapped:
            break
    return values


values = [64, 25, 12, 22, 11, 25]
print("Original list:", values)
print("Sorted list:", bubble_sort(values))
```

### Sample Output

```text
Original list: [64, 25, 12, 22, 11, 25]
Sorted list: [11, 12, 22, 25, 25, 64]
```

[⬆ Back to Index](#index)

---

## Program 7: Selection Sort

### Aim

To write a Python program to sort a list by selecting the smallest remaining element at each step.

### Program

```python
def selection_sort(values):
    for start in range(len(values) - 1):
        smallest = start
        for i in range(start + 1, len(values)):
            if values[i] < values[smallest]:
                smallest = i
        values[start], values[smallest] = values[smallest], values[start]
    return values


values = [64, 25, 12, 22, 11, 25]
print("Original list:", values)
print("Sorted list:", selection_sort(values))
```

### Sample Output

```text
Original list: [64, 25, 12, 22, 11, 25]
Sorted list: [11, 12, 22, 25, 25, 64]
```

[⬆ Back to Index](#index)

---

## Program 8: Insertion Sort

### Aim

To write a Python program to sort a list by inserting each element into the sorted portion.

### Program

```python
def insertion_sort(values):
    for i in range(1, len(values)):
        current = values[i]
        j = i - 1
        while j >= 0 and values[j] > current:
            values[j + 1] = values[j]
            j -= 1
        values[j + 1] = current
    return values


values = [64, 25, 12, 22, 11, 25]
print("Original list:", values)
print("Sorted list:", insertion_sort(values))
```

### Sample Output

```text
Original list: [64, 25, 12, 22, 11, 25]
Sorted list: [11, 12, 22, 25, 25, 64]
```

[⬆ Back to Index](#index)

---

## Program 9: Merge Sort

### Aim

To write a Python program to sort a list by recursively splitting it and merging the sorted halves.

### Program

```python
def merge_sort(values):
    if len(values) <= 1:
        return values

    middle = len(values) // 2
    left = merge_sort(values[:middle])
    right = merge_sort(values[middle:])
    merged = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1

    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged


values = [64, 25, 12, 22, 11, 25]
print("Original list:", values)
print("Sorted list:", merge_sort(values))
```

### Sample Output

```text
Original list: [64, 25, 12, 22, 11, 25]
Sorted list: [11, 12, 22, 25, 25, 64]
```

[⬆ Back to Index](#index)

---

## Program 10: Quick Sort

### Aim

To write a Python program to sort a list by partitioning elements around a pivot.

### Program

```python
def quick_sort(values):
    if len(values) <= 1:
        return values

    pivot = values[len(values) // 2]
    smaller = [value for value in values if value < pivot]
    equal = [value for value in values if value == pivot]
    larger = [value for value in values if value > pivot]
    return quick_sort(smaller) + equal + quick_sort(larger)


values = [64, 25, 12, 22, 11, 25]
print("Original list:", values)
print("Sorted list:", quick_sort(values))
```

### Sample Output

```text
Original list: [64, 25, 12, 22, 11, 25]
Sorted list: [11, 12, 22, 25, 25, 64]
```

[⬆ Back to Index](#index)

---

## Program 11: Time and Memory Comparison of All Sortings

### Aim

To write a Python program to compare the elapsed time and peak traced memory of the five sorting algorithms on identical input.

Both measurements include copying the input list so each sort starts with the same unsorted data. Elapsed time and peak Python memory traced by `tracemalloc` vary by run and environment.

### Program

```python
from random import Random

from time import perf_counter
import tracemalloc


def measure(operation):
    # Time the operation separately so tracing overhead does not affect elapsed time.
    start = perf_counter()
    result = operation()
    elapsed_ms = (perf_counter() - start) * 1_000

    tracemalloc.start()
    try:
        operation()
        _, peak_bytes = tracemalloc.get_traced_memory()
    finally:
        tracemalloc.stop()

    return result, elapsed_ms, peak_bytes / 1024


def bubble_sort(values):
    for end in range(len(values) - 1, 0, -1):
        swapped = False
        for i in range(end):
            if values[i] > values[i + 1]:
                values[i], values[i + 1] = values[i + 1], values[i]
                swapped = True
        if not swapped:
            break
    return values


def selection_sort(values):
    for start in range(len(values) - 1):
        smallest = start
        for i in range(start + 1, len(values)):
            if values[i] < values[smallest]:
                smallest = i
        values[start], values[smallest] = values[smallest], values[start]
    return values


def insertion_sort(values):
    for i in range(1, len(values)):
        current = values[i]
        j = i - 1
        while j >= 0 and values[j] > current:
            values[j + 1] = values[j]
            j -= 1
        values[j + 1] = current
    return values


def merge_sort(values):
    if len(values) <= 1:
        return values

    middle = len(values) // 2
    left = merge_sort(values[:middle])
    right = merge_sort(values[middle:])
    merged = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1

    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged


def quick_sort(values):
    if len(values) <= 1:
        return values

    pivot = values[len(values) // 2]
    smaller = [value for value in values if value < pivot]
    equal = [value for value in values if value == pivot]
    larger = [value for value in values if value > pivot]
    return quick_sort(smaller) + equal + quick_sort(larger)


rng = Random(42)
values = [rng.randrange(1000) for _ in range(500)]
expected = sorted(values)
algorithms = [
    ("Bubble", bubble_sort),
    ("Selection", selection_sort),
    ("Insertion", insertion_sort),
    ("Merge", merge_sort),
    ("Quick", quick_sort),
]

print(f"{'Sort':<12} {'Time (ms)':>12} {'Peak (KiB)':>12}")
for name, algorithm in algorithms:
    # Each call sorts a fresh copy of the same input.
    result, elapsed, peak = measure(lambda: algorithm(values.copy()))
    assert result == expected
    print(f"{name:<12} {elapsed:>12.3f} {peak:>12.3f}")
```

### Sample Output

```text
Sort            Time (ms)   Peak (KiB)
Bubble              8.570        4.125
Selection           3.060        4.152
Insertion           3.130        4.051
Merge               0.661       12.234
Quick               0.424       22.711
```

[⬆ Back to Index](#index)

---

## Program 12: Linear Search

### Aim

To write a Python program to find the zero-based index of an element by scanning the list.

### Program

```python
def linear_search(values, target):
    for index, value in enumerate(values):
        if value == target:
            return index
    return -1


values = [14, 8, 2, 19, 5]
target = 19
index = linear_search(values, target)

print("List:", values)
print("Target:", target)
if index == -1:
    print("Element not found.")
else:
    print("Element found at index", index)
```

### Sample Output

```text
List: [14, 8, 2, 19, 5]
Target: 19
Element found at index 3
```

[⬆ Back to Index](#index)

---

## Program 13: Binary Search

### Aim

To write a Python program to find the zero-based index of an element in a sorted list by halving the search range.

### Program

```python
def binary_search(values, target):
    low, high = 0, len(values) - 1

    while low <= high:
        middle = (low + high) // 2
        if values[middle] == target:
            return middle
        if values[middle] < target:
            low = middle + 1
        else:
            high = middle - 1

    return -1


values = [2, 5, 8, 14, 19]
target = 19
index = binary_search(values, target)

print("List:", values)
print("Target:", target)
if index == -1:
    print("Element not found.")
else:
    print("Element found at index", index)
```

### Sample Output

```text
List: [2, 5, 8, 14, 19]
Target: 19
Element found at index 4
```

[⬆ Back to Index](#index)

---

## Program 14: Time and Memory Comparison of Linear and Binary Searching

### Aim

To write a Python program to compare linear and binary search on the same sorted list and target.

The list is already sorted. List creation and sorting are outside the measurements. Elapsed time and peak Python memory traced by `tracemalloc` vary by run and environment.

### Program

```python
from time import perf_counter
import tracemalloc


def measure(operation):
    # Time the operation separately so tracing overhead does not affect elapsed time.
    start = perf_counter()
    result = operation()
    elapsed_ms = (perf_counter() - start) * 1_000

    tracemalloc.start()
    try:
        operation()
        _, peak_bytes = tracemalloc.get_traced_memory()
    finally:
        tracemalloc.stop()

    return result, elapsed_ms, peak_bytes / 1024


def linear_search(values, target):
    for index, value in enumerate(values):
        if value == target:
            return index
    return -1


def binary_search(values, target):
    low, high = 0, len(values) - 1

    while low <= high:
        middle = (low + high) // 2
        if values[middle] == target:
            return middle
        if values[middle] < target:
            low = middle + 1
        else:
            high = middle - 1

    return -1


values = list(range(100_000))
target = 99_999

print(f"{'Search':<12} {'Index':>7} {'Time (ms)':>12} {'Peak (KiB)':>12}")
for name, search in [("Linear", linear_search), ("Binary", binary_search)]:
    index, elapsed, peak = measure(lambda: search(values, target))
    assert index == target
    print(f"{name:<12} {index:>7} {elapsed:>12.3f} {peak:>12.3f}")
```

### Sample Output

```text
Search         Index    Time (ms)   Peak (KiB)
Linear         99999        2.541        0.172
Binary         99999        0.009        0.156
```

[⬆ Back to Index](#index)

---

## Program 15: Time and Memory Comparison of Different Time Complexities

### Aim

To write a Python program to measure representative constant, logarithmic, linear, linearithmic, and quadratic operations for several input sizes.

Each function represents one growth rate using simple loop or arithmetic operations. Elapsed time and peak Python memory traced by `tracemalloc` vary by run and environment.

### Program

```python
from time import perf_counter
import tracemalloc


def measure(operation):
    # Time the operation separately so tracing overhead does not affect elapsed time.
    start = perf_counter()
    result = operation()
    elapsed_ms = (perf_counter() - start) * 1_000

    tracemalloc.start()
    try:
        operation()
        _, peak_bytes = tracemalloc.get_traced_memory()
    finally:
        tracemalloc.stop()

    return result, elapsed_ms, peak_bytes / 1024


def constant_work(n):
    return n + 1


def logarithmic_work(n):
    while n > 1:
        n //= 2
    return n


def linear_work(n):
    return sum(range(n))


def linearithmic_work(n):
    total = 0
    for _ in range(n):
        remaining = n
        while remaining > 1:
            total += 1
            remaining //= 2
    return total


def quadratic_work(n):
    total = 0
    for i in range(n):
        for j in range(n):
            total += i + j
    return total


operations = [
    ("O(1)", constant_work),
    ("O(log n)", logarithmic_work),
    ("O(n)", linear_work),
    ("O(n log n)", linearithmic_work),
    ("O(n^2)", quadratic_work),
]

print(f"{'n':>4}  {'Complexity':<12} {'Time (ms)':>12} {'Peak (KiB)':>12}")
for n in (100, 200, 400):
    for label, operation in operations:
        _, elapsed, peak = measure(lambda: operation(n))
        print(f"{n:>4}  {label:<12} {elapsed:>12.3f} {peak:>12.3f}")
```

### Sample Output

```text
n  Complexity      Time (ms)   Peak (KiB)
 100  O(1)                0.001        0.000
 100  O(log n)            0.001        0.000
 100  O(n)                0.002        0.086
 100  O(n log n)          0.019        0.102
 100  O(n^2)              0.206        0.156
 200  O(1)                0.000        0.000
 200  O(log n)            0.001        0.000
 200  O(n)                0.001        0.086
 200  O(n log n)          0.046        0.102
 200  O(n^2)              0.905        0.172
 400  O(1)                0.001        0.031
 400  O(log n)            0.001        0.000
 400  O(n)                0.004        0.148
 400  O(n log n)          0.136        0.133
 400  O(n^2)              4.725        0.250
```

[⬆ Back to Index](#index)

---

## Program 16: Undirected Graph

### Aim

To write a Python program to build and display an undirected graph using an adjacency list.

### Program

```python
vertices = ["A", "B", "C", "D"]
edges = [("A", "B"), ("A", "C"), ("B", "D")]
graph = {vertex: [] for vertex in vertices}

for source, destination in edges:
    graph[source].append(destination)
    graph[destination].append(source)

for vertex, neighbors in graph.items():
    print(vertex, "->", neighbors)
```

### Sample Output

```text
A -> ['B', 'C']
B -> ['A', 'D']
C -> ['A']
D -> ['B']
```

[⬆ Back to Index](#index)

---

## Program 17: Directed Graph

### Aim

To write a Python program to build and display a directed graph using an adjacency list.

### Program

```python
vertices = ["A", "B", "C", "D"]
edges = [("A", "B"), ("A", "C"), ("B", "D")]
graph = {vertex: [] for vertex in vertices}

for source, destination in edges:
    graph[source].append(destination)

for vertex, neighbors in graph.items():
    print(vertex, "->", neighbors)
```

### Sample Output

```text
A -> ['B', 'C']
B -> ['D']
C -> []
D -> []
```

[⬆ Back to Index](#index)

---

## Program 18: Weighted Graph

### Aim

To write a Python program to build and display an undirected graph with weighted edges.

### Program

```python
vertices = ["A", "B", "C", "D"]
edges = [("A", "B", 4), ("A", "C", 2), ("B", "D", 5)]
graph = {vertex: [] for vertex in vertices}

for source, destination, weight in edges:
    graph[source].append((destination, weight))
    graph[destination].append((source, weight))

for vertex, neighbors in graph.items():
    print(vertex, "->", neighbors)
```

### Sample Output

```text
A -> [('B', 4), ('C', 2)]
B -> [('A', 4), ('D', 5)]
C -> [('A', 2)]
D -> [('B', 5)]
```

[⬆ Back to Index](#index)

---

## Program 19: Directed and Weighted Graph

### Aim

To write a Python program to build and display a directed graph with weighted edges.

### Program

```python
vertices = ["A", "B", "C", "D"]
edges = [("A", "B", 4), ("A", "C", 2), ("B", "D", 5)]
graph = {vertex: [] for vertex in vertices}

for source, destination, weight in edges:
    graph[source].append((destination, weight))

for vertex, neighbors in graph.items():
    print(vertex, "->", neighbors)
```

### Sample Output

```text
A -> [('B', 4), ('C', 2)]
B -> [('D', 5)]
C -> []
D -> []
```

[⬆ Back to Index](#index)

---

## Program 20: BFS Graph

### Aim

To write a Python program to traverse the vertices reachable from a starting vertex using breadth-first search.

### Program

```python
from collections import deque


def bfs(graph, start):
    visited = {start}
    queue = deque([start])
    order = []

    while queue:
        vertex = queue.popleft()
        order.append(vertex)
        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return order


graph = {
    "A": ["B", "C"],
    "B": ["A", "D", "E"],
    "C": ["A", "F"],
    "D": ["B"],
    "E": ["B"],
    "F": ["C"],
}

print("BFS traversal:", " ".join(bfs(graph, "A")))
```

### Sample Output

```text
BFS traversal: A B C D E F
```

[⬆ Back to Index](#index)

---

## Program 21: DFS Graph

### Aim

To write a Python program to traverse the vertices reachable from a starting vertex using depth-first search.

### Program

```python
def dfs(graph, start):
    visited = set()
    order = []

    def visit(vertex):
        visited.add(vertex)
        order.append(vertex)
        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visit(neighbor)

    visit(start)
    return order


graph = {
    "A": ["B", "C"],
    "B": ["A", "D", "E"],
    "C": ["A", "F"],
    "D": ["B"],
    "E": ["B"],
    "F": ["C"],
}

print("DFS traversal:", " ".join(dfs(graph, "A")))
```

### Sample Output

```text
DFS traversal: A B D E C F
```

[⬆ Back to Index](#index)

---

## Program 22: Dijkstra's Algorithm

### Aim

To write a Python program to find shortest distances from one source in a graph with non-negative edge weights.

### Program

```python
from heapq import heappop, heappush
from math import inf


def dijkstra(graph, source):
    distance = {vertex: inf for vertex in graph}
    distance[source] = 0
    queue = [(0, source)]

    while queue:
        cost, vertex = heappop(queue)
        if cost != distance[vertex]:
            continue

        for neighbor, weight in graph[vertex]:
            new_cost = cost + weight
            if new_cost < distance[neighbor]:
                distance[neighbor] = new_cost
                heappush(queue, (new_cost, neighbor))

    return distance


graph = {
    "A": [("B", 4), ("C", 1)],
    "B": [("D", 1)],
    "C": [("B", 2), ("D", 5)],
    "D": [],
}

for vertex, cost in dijkstra(graph, "A").items():
    print(f"A -> {vertex}: {cost}")
```

### Sample Output

```text
A -> A: 0
A -> B: 3
A -> C: 1
A -> D: 4
```

[⬆ Back to Index](#index)

---

## Program 23: Bellman-Ford Algorithm

### Aim

To write a Python program to find single-source shortest distances with negative edges and detect reachable negative cycles.

### Program

```python
from math import inf


def bellman_ford(vertices, edges, source):
    distance = {vertex: inf for vertex in vertices}
    distance[source] = 0

    for _ in range(len(vertices) - 1):
        updated = False
        for start, end, weight in edges:
            if distance[start] + weight < distance[end]:
                distance[end] = distance[start] + weight
                updated = True
        if not updated:
            break

    for start, end, weight in edges:
        if distance[start] + weight < distance[end]:
            raise ValueError("A negative-weight cycle is reachable from the source.")

    return distance


vertices = ["A", "B", "C", "D"]
edges = [("A", "B", 4), ("A", "C", 5), ("B", "C", -2), ("C", "D", 3)]

try:
    for vertex, cost in bellman_ford(vertices, edges, "A").items():
        print(f"A -> {vertex}: {cost}")
except ValueError as error:
    print(error)
```

### Sample Output

```text
A -> A: 0
A -> B: 4
A -> C: 2
A -> D: 5
```

[⬆ Back to Index](#index)

---

## Program 24: Prim's Algorithm

### Aim

To write a Python program to find a minimum spanning tree of a connected, undirected weighted graph.

### Program

```python
from heapq import heapify, heappop, heappush


def prim(graph, start):
    visited = {start}
    queue = [(weight, start, vertex) for vertex, weight in graph[start]]
    heapify(queue)
    tree = []
    total_weight = 0

    while queue and len(visited) < len(graph):
        weight, source, destination = heappop(queue)
        if destination in visited:
            continue

        visited.add(destination)
        tree.append((source, destination, weight))
        total_weight += weight

        for neighbor, edge_weight in graph[destination]:
            if neighbor not in visited:
                heappush(queue, (edge_weight, destination, neighbor))

    if len(visited) != len(graph):
        raise ValueError("A spanning tree requires a connected graph.")

    return tree, total_weight


graph = {
    "A": [("B", 1), ("C", 3)],
    "B": [("A", 1), ("C", 2), ("D", 4)],
    "C": [("A", 3), ("B", 2), ("D", 5)],
    "D": [("B", 4), ("C", 5)],
}

tree, total = prim(graph, "A")
for source, destination, weight in tree:
    print(f"{source} - {destination}: {weight}")
print("Total weight =", total)
```

### Sample Output

```text
A - B: 1
B - C: 2
B - D: 4
Total weight = 7
```

[⬆ Back to Index](#index)

---

## Program 25: Kruskal's Algorithm

### Aim

To write a Python program to find a minimum spanning tree by adding the lightest edges that do not form a cycle.

### Program

```python
def kruskal(vertices, edges):
    parent = {vertex: vertex for vertex in vertices}
    size = {vertex: 1 for vertex in vertices}

    def find(vertex):
        while vertex != parent[vertex]:
            parent[vertex] = parent[parent[vertex]]
            vertex = parent[vertex]
        return vertex

    tree = []
    total_weight = 0

    for source, destination, weight in sorted(edges, key=lambda edge: edge[2]):
        root_a = find(source)
        root_b = find(destination)
        if root_a == root_b:
            continue

        if size[root_a] < size[root_b]:
            root_a, root_b = root_b, root_a
        parent[root_b] = root_a
        size[root_a] += size[root_b]

        tree.append((source, destination, weight))
        total_weight += weight
        if len(tree) == len(vertices) - 1:
            break

    if vertices and len(tree) != len(vertices) - 1:
        raise ValueError("A spanning tree requires a connected graph.")

    return tree, total_weight


vertices = ["A", "B", "C", "D"]
edges = [("A", "B", 1), ("A", "C", 3), ("B", "C", 2),
         ("B", "D", 4), ("C", "D", 5)]

tree, total = kruskal(vertices, edges)
for source, destination, weight in tree:
    print(f"{source} - {destination}: {weight}")
print("Total weight =", total)
```

### Sample Output

```text
A - B: 1
B - C: 2
B - D: 4
Total weight = 7
```

[⬆ Back to Index](#index)

---

## Program 26: Floyd-Warshall Algorithm

### Aim

To write a Python program to find shortest distances between all pairs of vertices using a distance matrix.

### Program

```python
from math import inf


def floyd_warshall(matrix):
    n = len(matrix)
    distance = [row[:] for row in matrix]

    for via in range(n):
        for source in range(n):
            for destination in range(n):
                through_via = distance[source][via] + distance[via][destination]
                if through_via < distance[source][destination]:
                    distance[source][destination] = through_via

    if any(distance[i][i] < 0 for i in range(n)):
        raise ValueError("The graph contains a negative-weight cycle.")

    return distance


graph = [
    [0,   3,   inf, 7],
    [8,   0,   2,   inf],
    [5,   inf, 0,   1],
    [2,   inf, inf, 0],
]

print("Shortest-distance matrix:")
for row in floyd_warshall(graph):
    print(" ".join(map(str, row)))
```

### Sample Output

```text
Shortest-distance matrix:
0 3 5 6
5 0 2 3
3 6 0 1
2 5 7 0
```

[⬆ Back to Index](#index)

---

## Program 27: 0/1 Knapsack Problem

### Aim

To write a Python program to maximize the total value within the capacity by taking each item at most once.

### Program

```python
def knapsack(weights, values, capacity):
    n = len(weights)
    best = [[0] * (capacity + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        weight = weights[i - 1]
        value = values[i - 1]
        for limit in range(capacity + 1):
            best[i][limit] = best[i - 1][limit]
            if weight <= limit:
                best[i][limit] = max(
                    best[i][limit],
                    value + best[i - 1][limit - weight],
                )

    return best[n][capacity]


weights = [10, 20, 30]
values = [60, 100, 120]
capacity = 50
print("Maximum value =", knapsack(weights, values, capacity))
```

### Sample Output

```text
Maximum value = 220
```

[⬆ Back to Index](#index)

---

## Program 28: Fractional Knapsack

### Aim

To write a Python program to maximize the total value by taking whole items or fractions in descending value-to-weight order.

### Program

```python
def fractional_knapsack(items, capacity):
    ordered = sorted(items, key=lambda item: item[1] / item[0], reverse=True)
    total_value = 0.0

    for weight, value in ordered:
        if capacity == 0:
            break

        taken_weight = min(weight, capacity)
        total_value += value * taken_weight / weight
        capacity -= taken_weight

    return total_value


# Each pair contains (weight, value). Weights are positive.
items = [(10, 60), (20, 100), (30, 120)]
capacity = 50
print(f"Maximum value = {fractional_knapsack(items, capacity):.2f}")
```

### Sample Output

```text
Maximum value = 240.00
```

[⬆ Back to Index](#index)

## Program 7: Selection Sort

### Aim

To write a Python program to sort a list by selecting the smallest remaining element at each step.

### Program

```python
def selection_sort(values):
    for start in range(len(values) - 1):
        smallest = start
        for i in range(start + 1, len(values)):
            if values[i] < values[smallest]:
                smallest = i
        values[start], values[smallest] = values[smallest], values[start]
    return values


values = [64, 25, 12, 22, 11, 25]
print("Original list:", values)
print("Sorted list:", selection_sort(values))
```

### Sample Output

```text
Original list: [64, 25, 12, 22, 11, 25]
Sorted list: [11, 12, 22, 25, 25, 64]
```

[⬆ Back to Index](#index)

---
