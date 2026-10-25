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
12. [BFS and DFS](#12-bfs-and-dfs)
13. [Dijkstra Algorithm](#13-dijkstra-algorithm)
14. [Bellman-Ford Algorithm](#14-bellman-ford-algorithm)
15. [Prim's Algorithm](#15-prims-algorithm)
16. [Kruskal's Algorithm](#16-kruskals-algorithm)
17. [Plot Complexity Curves](#17-plot-complexity-curves)
18. [Measure Execution Time](#18-measure-execution-time)
19. [Measure Memory Usage](#19-measure-memory-usage)
20. [Class Method and Static Method](#20-class-method-and-static-method)
21. [Delete an Object](#21-delete-an-object)


---

## 1. Linear Search

**Idea:** Check each element from left to right until the target is found.

- **Best time:** `O(1)` — target is the first element.
- **Average/Worst time:** `O(n)`.
- **Auxiliary space:** `O(1)`.

```python
from time import perf_counter
import tracemalloc

def measure(func, *args, **kwargs):
    tracemalloc.start()
    start = perf_counter()
    result = func(*args, **kwargs)
    elapsed = perf_counter() - start
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print("Result:", result)
    print(f"Elapsed time: {elapsed:.8f} seconds")
    print(f"Peak traced allocation: {peak} bytes")
    return result

def linear_search(arr, target):
    for index, value in enumerate(arr):
        if value == target:
            return index
    return -1

if __name__ == "__main__":
    data = [12, 7, 25, 3, 18]
    measure(linear_search, data, 3)
```

---

## 2. Binary Search

**Idea:** Repeatedly halve the search range. The input must already be sorted.

- **Best time:** `O(1)`.
- **Average/Worst time:** `O(log n)`.
- **Auxiliary space:** `O(1)` for this iterative implementation.

```python
from time import perf_counter
import tracemalloc

def measure(func, *args, **kwargs):
    tracemalloc.start()
    start = perf_counter()
    result = func(*args, **kwargs)
    elapsed = perf_counter() - start
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print("Result:", result)
    print(f"Elapsed time: {elapsed:.8f} seconds")
    print(f"Peak traced allocation: {peak} bytes")
    return result

def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            return mid
        if arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1

if __name__ == "__main__":
    data = [3, 7, 12, 18, 25, 31]
    measure(binary_search, data, 18)
```

---

## 3. Selection Sort

**Idea:** Find the smallest remaining element and place it at the current position.

- **Best/Average/Worst time:** `O(n²)`.
- **Auxiliary space:** `O(1)`; sorts the list in place.

```python
from time import perf_counter
import tracemalloc

def measure(func, *args, **kwargs):
    tracemalloc.start()
    start = perf_counter()
    result = func(*args, **kwargs)
    elapsed = perf_counter() - start
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print("Result:", result)
    print(f"Elapsed time: {elapsed:.8f} seconds")
    print(f"Peak traced allocation: {peak} bytes")
    return result

def selection_sort(arr):
    n = len(arr)
    for i in range(n - 1):
        min_index = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_index]:
                min_index = j
        arr[i], arr[min_index] = arr[min_index], arr[i]
    return arr

if __name__ == "__main__":
    measure(selection_sort, [64, 25, 12, 22, 11])
```

---

## 4. Insertion Sort

**Idea:** Grow a sorted prefix by inserting each new value into its correct place.

- **Best time:** `O(n)` when already sorted.
- **Average/Worst time:** `O(n²)`.
- **Auxiliary space:** `O(1)`.

```python
from time import perf_counter
import tracemalloc

def measure(func, *args, **kwargs):
    tracemalloc.start()
    start = perf_counter()
    result = func(*args, **kwargs)
    elapsed = perf_counter() - start
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print("Result:", result)
    print(f"Elapsed time: {elapsed:.8f} seconds")
    print(f"Peak traced allocation: {peak} bytes")
    return result

def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
    return arr

if __name__ == "__main__":
    measure(insertion_sort, [5, 2, 4, 6, 1, 3])
```

---

## 5. Bubble Sort

**Idea:** Compare adjacent elements and swap them if they are out of order. Stop early if a pass makes no swaps.

- **Best time:** `O(n)` with the early-stop flag.
- **Average/Worst time:** `O(n²)`.
- **Auxiliary space:** `O(1)`.

```python
from time import perf_counter
import tracemalloc

def measure(func, *args, **kwargs):
    tracemalloc.start()
    start = perf_counter()
    result = func(*args, **kwargs)
    elapsed = perf_counter() - start
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print("Result:", result)
    print(f"Elapsed time: {elapsed:.8f} seconds")
    print(f"Peak traced allocation: {peak} bytes")
    return result

def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        swapped = False
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:
            break
    return arr

if __name__ == "__main__":
    measure(bubble_sort, [5, 1, 4, 2, 8])
```

---

## 6. Merge Sort

**Idea:** Divide the list into halves, sort each half recursively, then merge the sorted halves.

- **Best/Average/Worst time:** `O(n log n)`.
- **Auxiliary space:** `O(n)` for temporary merged lists and recursion overhead.

```python
from time import perf_counter
import tracemalloc

def measure(func, *args, **kwargs):
    tracemalloc.start()
    start = perf_counter()
    result = func(*args, **kwargs)
    elapsed = perf_counter() - start
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print("Result:", result)
    print(f"Elapsed time: {elapsed:.8f} seconds")
    print(f"Peak traced allocation: {peak} bytes")
    return result

def merge_sort(arr):
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])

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

if __name__ == "__main__":
    measure(merge_sort, [38, 27, 43, 3, 9, 82, 10])
```

---

## 7. Quick Sort

**Idea:** Choose a pivot, partition values around it, then sort each partition. This version uses a last-element pivot and in-place partitioning.

- **Best/Average time:** `O(n log n)`.
- **Worst time:** `O(n²)` (for example, consistently poor pivots).
- **Auxiliary space:** Average `O(log n)` recursion stack; worst `O(n)`.

```python
from time import perf_counter
import tracemalloc

def measure(func, *args, **kwargs):
    tracemalloc.start()
    start = perf_counter()
    result = func(*args, **kwargs)
    elapsed = perf_counter() - start
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print("Result:", result)
    print(f"Elapsed time: {elapsed:.8f} seconds")
    print(f"Peak traced allocation: {peak} bytes")
    return result

def quick_sort(arr):
    def partition(low, high):
        pivot = arr[high]
        i = low - 1
        for j in range(low, high):
            if arr[j] <= pivot:
                i += 1
                arr[i], arr[j] = arr[j], arr[i]
        arr[i + 1], arr[high] = arr[high], arr[i + 1]
        return i + 1

    def sort(low, high):
        if low < high:
            pivot_index = partition(low, high)
            sort(low, pivot_index - 1)
            sort(pivot_index + 1, high)

    sort(0, len(arr) - 1)
    return arr

if __name__ == "__main__":
    measure(quick_sort, [10, 7, 8, 9, 1, 5])
```

---

## 8. Directed Graph (DG)

**Representation:** Adjacency list using a Python dictionary of lists. An edge `u -> v` is stored only in `u`'s list.

- **Build time:** `O(V + E)` when initializing vertices and adding edges.
- **Space:** `O(V + E)` for vertices and adjacency lists.

```python
from time import perf_counter
import tracemalloc

def measure(func, *args, **kwargs):
    tracemalloc.start()
    start = perf_counter()
    result = func(*args, **kwargs)
    elapsed = perf_counter() - start
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print("Result:", result)
    print(f"Elapsed time: {elapsed:.8f} seconds")
    print(f"Peak traced allocation: {peak} bytes")
    return result

def build_directed_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}
    for u, v in edges:
        graph[u].append(v)
    return graph

if __name__ == "__main__":
    vertices = [0, 1, 2, 3]
    edges = [(0, 1), (0, 2), (2, 3)]
    measure(build_directed_graph, vertices, edges)
```

---

## 9. Undirected Graph (UG)

**Representation:** For every edge `(u, v)`, add `v` to `u`'s list and `u` to `v`'s list.

- **Build time:** `O(V + E)`.
- **Space:** `O(V + E)`; each undirected edge appears in two adjacency lists.

```python
from time import perf_counter
import tracemalloc

def measure(func, *args, **kwargs):
    tracemalloc.start()
    start = perf_counter()
    result = func(*args, **kwargs)
    elapsed = perf_counter() - start
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print("Result:", result)
    print(f"Elapsed time: {elapsed:.8f} seconds")
    print(f"Peak traced allocation: {peak} bytes")
    return result

def build_undirected_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    return graph

if __name__ == "__main__":
    vertices = [0, 1, 2, 3]
    edges = [(0, 1), (0, 2), (2, 3)]
    measure(build_undirected_graph, vertices, edges)
```

---

## 10. Directed Weighted Graph (DWG)

**Representation:** Each adjacency-list entry is `(neighbor, weight)`. A directed edge `u -> v` with weight `w` is stored as `(v, w)` under `u`.

- **Build time:** `O(V + E)`.
- **Space:** `O(V + E)`.

```python
from time import perf_counter
import tracemalloc

def measure(func, *args, **kwargs):
    tracemalloc.start()
    start = perf_counter()
    result = func(*args, **kwargs)
    elapsed = perf_counter() - start
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print("Result:", result)
    print(f"Elapsed time: {elapsed:.8f} seconds")
    print(f"Peak traced allocation: {peak} bytes")
    return result

def build_directed_weighted_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}
    for u, v, weight in edges:
        graph[u].append((v, weight))
    return graph

if __name__ == "__main__":
    vertices = ["A", "B", "C", "D"]
    edges = [("A", "B", 5), ("A", "C", 2), ("C", "D", 7)]
    measure(build_directed_weighted_graph, vertices, edges)
```

---

## 11. Undirected Weighted Graph (UWG)

**Representation:** For each weighted edge `(u, v, w)`, store `(v, w)` under `u` and `(u, w)` under `v`.

- **Build time:** `O(V + E)`.
- **Space:** `O(V + E)`; each edge is stored twice.

```python
from time import perf_counter
import tracemalloc

def measure(func, *args, **kwargs):
    tracemalloc.start()
    start = perf_counter()
    result = func(*args, **kwargs)
    elapsed = perf_counter() - start
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print("Result:", result)
    print(f"Elapsed time: {elapsed:.8f} seconds")
    print(f"Peak traced allocation: {peak} bytes")
    return result

def build_undirected_weighted_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}
    for u, v, weight in edges:
        graph[u].append((v, weight))
        graph[v].append((u, weight))
    return graph

if __name__ == "__main__":
    vertices = ["A", "B", "C", "D"]
    edges = [("A", "B", 5), ("A", "C", 2), ("C", "D", 7)]
    measure(build_undirected_weighted_graph, vertices, edges)
```

---

## 12. BFS and DFS

**Question:** Traverse an undirected graph using Breadth-First Search and Depth-First Search.

```python
from collections import deque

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

    def BFS(self, start):
        visited = {start}
        queue = deque([start])
        while queue:
            node = queue.popleft()
            print(node.data, end=" ")
            for neighbor in node.neighbors:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)

    def DFS(self, start, visited=None):
        if visited is None:
            visited = set()
        visited.add(start)
        print(start.data, end=" ")
        for neighbor in start.neighbors:
            if neighbor not in visited:
                self.DFS(neighbor, visited)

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

print("BFS:")
graph.BFS(A)
print("\nDFS:")
graph.DFS(A)
```

- **Time:** `O(V + E)` for both
- **Space:** `O(V)` auxiliary space

---

## 13. Dijkstra Algorithm

**Question:** Find shortest distances from a source node when all edge weights are non-negative.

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
        node1.neighbors.append((node2, weight))  # directed edge

    def dijkstra(self, source):
        distance = {node: float("inf") for node in self.nodes}
        distance[source] = 0
        visited = set()

        while len(visited) < len(self.nodes):
            current = None
            min_distance = float("inf")
            for node in self.nodes:
                if node not in visited and distance[node] < min_distance:
                    min_distance = distance[node]
                    current = node
            if current is None:
                break
            visited.add(current)
            for neighbor, weight in current.neighbors:
                new_distance = distance[current] + weight
                if new_distance < distance[neighbor]:
                    distance[neighbor] = new_distance
        return distance

g = Graph()
A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")
g.add_edge(A, B, 4)
g.add_edge(A, C, 1)
g.add_edge(C, B, 2)
g.add_edge(B, D, 1)
g.add_edge(C, D, 5)
for node, dist in g.dijkstra(A).items():
    print(node.data, dist)
```

- **Time:** `O(V² + E)` for this implementation
- **Space:** `O(V)` auxiliary space

---

## 14. Bellman-Ford Algorithm

**Question:** Find shortest distances with possible negative edges and detect reachable negative-weight cycles.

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
        node1.neighbors.append((node2, weight))  # directed edge

    def bellman_ford(self, source):
        distance = {node: float("inf") for node in self.nodes}
        distance[source] = 0
        for _ in range(len(self.nodes) - 1):
            changed = False
            for node in self.nodes:
                for neighbor, weight in node.neighbors:
                    if distance[node] != float("inf"):
                        candidate = distance[node] + weight
                        if candidate < distance[neighbor]:
                            distance[neighbor] = candidate
                            changed = True
            if not changed:
                break

        for node in self.nodes:
            for neighbor, weight in node.neighbors:
                if distance[node] != float("inf") and distance[node] + weight < distance[neighbor]:
                    print("Negative weight cycle detected!")
                    return None
        return distance

g = Graph()
A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")
g.add_edge(A, B, 4)
g.add_edge(A, C, 5)
g.add_edge(B, C, -2)
g.add_edge(C, D, 3)
result = g.bellman_ford(A)
if result is not None:
    for node, dist in result.items():
        print(node.data, dist)
```

- **Time:** `O(VE)`
- **Space:** `O(V)` auxiliary space

---

## 15. Prim's Algorithm

**Question:** Find a minimum spanning tree of a connected, undirected, weighted graph.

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

    def prim(self, source):
        visited = {source}
        mst = []
        total_cost = 0
        while len(visited) < len(self.nodes):
            selected_edge = None
            min_weight = float("inf")
            for node in visited:
                for neighbor, weight in node.neighbors:
                    if neighbor not in visited and weight < min_weight:
                        min_weight = weight
                        selected_edge = (node, neighbor, weight)
            if selected_edge is None:
                break
            node1, node2, weight = selected_edge
            mst.append((node1, node2, weight))
            total_cost += weight
            visited.add(node2)
        return mst, total_cost

g = Graph()
A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")
E = g.add_node("E")
g.add_edge(A, B, 2)
g.add_edge(A, C, 3)
g.add_edge(B, C, 1)
g.add_edge(B, D, 4)
g.add_edge(C, D, 5)
g.add_edge(C, E, 6)
g.add_edge(D, E, 2)
mst, cost = g.prim(A)
for u, v, weight in mst:
    print(u.data, "--", weight, "--", v.data)
print("Total Cost =", cost)
```

- **Time:** `O(V² + E)` for this implementation
- **Space:** `O(V)` auxiliary space

---

## 16. Kruskal's Algorithm

**Question:** Find a minimum spanning tree by choosing edges in ascending weight order.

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

    def kruskal(self):
        index = {node: i for i, node in enumerate(self.nodes)}
        edges = []
        for node in self.nodes:
            for neighbor, weight in node.neighbors:
                if index[node] < index[neighbor]:
                    edges.append((weight, node, neighbor))
        edges.sort()
        parent = {node: node for node in self.nodes}
        rank = {node: 0 for node in self.nodes}

        def find(node):
            if parent[node] != node:
                parent[node] = find(parent[node])
            return parent[node]

        def union(a, b):
            ra, rb = find(a), find(b)
            if ra == rb:
                return False
            if rank[ra] < rank[rb]:
                parent[ra] = rb
            elif rank[ra] > rank[rb]:
                parent[rb] = ra
            else:
                parent[rb] = ra
                rank[ra] += 1
            return True

        mst = []
        total_cost = 0
        for weight, u, v in edges:
            if union(u, v):
                mst.append((u, v, weight))
                total_cost += weight
            if len(mst) == len(self.nodes) - 1:
                break
        return mst, total_cost

g = Graph()
A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")
E = g.add_node("E")
g.add_edge(A, B, 2)
g.add_edge(A, C, 3)
g.add_edge(B, C, 1)
g.add_edge(B, D, 4)
g.add_edge(C, D, 5)
g.add_edge(C, E, 6)
g.add_edge(D, E, 2)
mst, cost = g.kruskal()
for u, v, weight in mst:
    print(u.data, "--", weight, "--", v.data)
print("Total Cost =", cost)
```

- **Time:** `O(E log E)`
- **Space:** `O(V + E)`

---

## 17. Plot Complexity Curves

**Question:** Plot `log(n)`, `n`, `n log(n)`, and `n²` using Matplotlib.

```python
import matplotlib.pyplot as plt
import math

x = [1, 2, 3, 4, 5]
y1 = [math.log(i) for i in x]
y2 = [i for i in x]
y3 = [i * math.log(i) for i in x]
y4 = [i * i for i in x]

plt.plot(x, y1, marker="o", label="log(n)")
plt.plot(x, y2, marker="o", label="n")
plt.plot(x, y3, marker="o", label="n log(n)")
plt.plot(x, y4, marker="o", label="n²")
plt.title("Time Complexity Comparison")
plt.xlabel("Input size (n)")
plt.ylabel("Operations (illustrative)")
plt.grid(True)
plt.legend()
plt.show()
```

- **Time:** `O(n)` to generate the value lists
- **Space:** `O(n)`

---

## 18. Measure Execution Time

**Question:** Measure the execution time of a code block.

```python
import time

start = time.perf_counter()
for i in range(1_000_000):
    pass
end = time.perf_counter()

print("Execution Time:", end - start, "seconds")
```

- **Time:** `O(n)` for the loop
- **Space:** `O(1)`

---

## 19. Measure Memory Usage

**Question:** Measure current and peak traced Python memory allocations.

```python
import tracemalloc

tracemalloc.start()
a = [i for i in range(100_000)]
current, peak = tracemalloc.get_traced_memory()
print("Current Memory:", current, "bytes")
print("Peak Memory:", peak, "bytes")
tracemalloc.stop()
```

- **Time:** `O(n)` to create the list
- **Space:** `O(n)` for the list

---

## 20. Class Method and Static Method

**Question:** Demonstrate class attributes, instance attributes, class methods, and static methods.

```python
class Test:
    a = 20

    def __init__(self, x):
        self.a = x

    @classmethod
    def clsTest(cls):
        print("class", cls.a)
        cls.a = 90

    @staticmethod
    def stTest():
        a = 10
        print("static", a)

print("out", Test.a)
t1 = Test(50)
t1.a = 40
t1.stTest()
Test.clsTest()
Test.stTest()
print("out", Test.a)
print("instance", t1.a)
```

- **Time:** `O(1)` for these operations
- **Space:** `O(1)`

---

## 21. Delete an Object

**Question:** Delete an object attribute and then delete the variable referring to the object.

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def myfunc(self):
        print("Hello my name is " + self.name)

p1 = Person("John", 36)
p1.myfunc()
del p1.age
# print(p1.age)  # AttributeError: age was deleted

del p1
# print(p1)  # NameError: p1 no longer exists
```

- **Time:** `O(1)` for these simple operations
- **Space:** The object is freed when no references remain; `del` removes a reference, not necessarily the object immediately.
