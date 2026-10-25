# DAA_Lab

## Index

1. [Linear Search](#1-linear-search)
2. [Binary Search](#2-binary-search)
3. [Selection Sort](#3-selection-sort)
4. [Insertion Sort](#4-insertion-sort)
5. [Bubble Sort](#5-bubble-sort)
6. [Merge Sort](#6-merge-sort)
7. [Quick Sort](#7-quick-sort)
8. [Directed Graph (DG)](#8-directed-graph-dg)
9. [Undirected Graph (UG)](#9-undirected-graph-ug)
10. [Directed Weighted Graph (DWG)](#10-directed-weighted-graph-dwg)
11. [Undirected Weighted Graph (UWG)](#11-undirected-weighted-graph-uwg)

---

## 1. Linear Search

**Question:** Find the target element in a list and return its index. Return `-1` if not found.

```python
def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i
    return -1
```

- **Time:** Best `O(1)`, Worst `O(n)`
- **Space:** `O(1)`

---

## 2. Binary Search

**Question:** Find the target element in a sorted list and return its index. Return `-1` if not found.

```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = (left + right) // 2

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1
```

- **Time:** Best `O(1)`, Worst `O(log n)`
- **Space:** `O(1)`

---

## 3. Selection Sort

**Question:** Sort a list in ascending order using Selection Sort.

```python
def selection_sort(arr):
    n = len(arr)

    for i in range(n):
        min_idx = i

        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j

        arr[i], arr[min_idx] = arr[min_idx], arr[i]

    return arr
```

- **Time:** `O(n²)`
- **Space:** `O(1)`

---

## 4. Insertion Sort

**Question:** Sort a list in ascending order using Insertion Sort.

```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1

        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1

        arr[j + 1] = key

    return arr
```

- **Time:** Best `O(n)`, Worst `O(n²)`
- **Space:** `O(1)`

---

## 5. Bubble Sort

**Question:** Sort a list in ascending order using Bubble Sort.

```python
def bubble_sort(arr):
    n = len(arr)

    for i in range(n):
        swapped = False

        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True

        if not swapped:
            break

    return arr
```

- **Time:** Best `O(n)`, Worst `O(n²)`
- **Space:** `O(1)`

---

## 6. Merge Sort

**Question:** Sort a list in ascending order using Merge Sort.

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])

    result = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    result.extend(left[i:])
    result.extend(right[j:])

    return result
```

- **Time:** `O(n log n)`
- **Space:** `O(n)`

---

## 7. Quick Sort

**Question:** Sort a list in ascending order using Quick Sort.

```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr

    pivot = arr[-1]
    left = [x for x in arr[:-1] if x <= pivot]
    right = [x for x in arr[:-1] if x > pivot]

    return quick_sort(left) + [pivot] + quick_sort(right)
```

- **Time:** Average `O(n log n)`, Worst `O(n²)`
- **Space:** Average `O(n)`, Worst `O(n²)` for this implementation

---

## 8. Directed Graph (DG)

**Question:** Implement a directed, unweighted graph using a list of nodes and their neighbors.

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []

class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()

graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)
graph.add_edge(C, D)

graph.print_graph()
```

**Output:**
```text
A -> B C
B -> D
C -> D
D ->
```

- **Add node:** `O(1)` amortized
- **Add edge:** `O(1)`
- **Print graph:** `O(V + E)`
- **Space:** `O(V + E)`

---

## 9. Undirected Graph (UG)

**Question:** Implement an undirected, unweighted graph using a list of nodes and their neighbors.

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []

class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()

graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")
E = graph.add_node("E")

graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)
graph.add_edge(C, D)
graph.add_edge(D, E)

graph.print_graph()
```

**Output:**
```text
A -> B C
B -> A D
C -> A D
D -> B C E
E -> D
```

- **Add node:** `O(1)` amortized
- **Add edge:** `O(1)`
- **Print graph:** `O(V + E)`
- **Space:** `O(V + E)`

---

## 10. Directed Weighted Graph (DWG)

**Question:** Implement a directed, weighted graph where each edge stores a destination node and its weight.

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []

class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"({neighbor.data}, {weight})", end=" ")
            print()

graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B, 5)
graph.add_edge(A, C, 3)
graph.add_edge(B, D, 2)
graph.add_edge(C, D, 7)

graph.print_graph()
```

**Output:**
```text
A -> (B, 5) (C, 3)
B -> (D, 2)
C -> (D, 7)
D ->
```

- **Add node:** `O(1)` amortized
- **Add edge:** `O(1)`
- **Print graph:** `O(V + E)`
- **Space:** `O(V + E)`

---

## 11. Undirected Weighted Graph (UWG)

**Question:** Implement an undirected, weighted graph where each edge stores a destination node and its weight.

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []

class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"({neighbor.data}, {weight})", end=" ")
            print()

graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")
E = graph.add_node("E")

graph.add_edge(A, B, 5)
graph.add_edge(A, C, 3)
graph.add_edge(B, D, 2)
graph.add_edge(C, D, 7)
graph.add_edge(D, E, 4)

graph.print_graph()
```

**Output:**
```text
A -> (B, 5) (C, 3)
B -> (A, 5) (D, 2)
C -> (A, 3) (D, 7)
D -> (B, 2) (C, 7) (E, 4)
E -> (D, 4)
```

- **Add node:** `O(1)` amortized
- **Add edge:** `O(1)`
- **Print graph:** `O(V + E)`
- **Space:** `O(V + E)`


