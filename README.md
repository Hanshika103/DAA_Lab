<div align="center">

<h1>MODY UNIVERSITY OF SCIENCE AND TECHNOLOGY</h1>

<h3>School of Engineering and Technology</h3>

<img width="154" height="157" alt="Mody_University_logo" src="https://github.com/user-attachments/assets/11e32514-7869-4f2d-afc9-b45171b58488" />

<h2>DESIGN AND ANALYSIS OF ALGORITHMS LAB</h2>

<h2>LAB RECORD</h2>

<br>

**Student Name:** Hanshika Mukati

**Enrollment Number:** 240041

**Faculty Name:** Dr. Prevesh Kumar Bishnoi

<br>

**Mody University of Science and Technology**

School of Engineering and Technology

Lakshmangarh, Rajasthan

</div>

<div style="page-break-after: always;"></div>

<a id="index"></a>

# INDEX

| S. No. | Program | Link |
|:------:|:--------|:-----|
| 1 | Linear Search | [Program 1](#program-1-linear-search) |
| 2 | Binary Search | [Program 2](#program-2-binary-search) |
| 3 | Selection Sort | [Program 3](#program-3-selection-sort) |
| 4 | Insertion Sort | [Program 4](#program-4-insertion-sort) |
| 5 | Bubble Sort | [Program 5](#program-5-bubble-sort) |
| 6 | Merge Sort | [Program 6](#program-6-merge-sort) |
| 7 | Quick Sort | [Program 7](#program-7-quick-sort) |
| 8 | Directed Graph (DG) | [Program 8](#program-8-directed-graph-dg) |
| 9 | Undirected Graph (UG) | [Program 9](#program-9-undirected-graph-ug) |
| 10 | Directed Weighted Graph (DWG) | [Program 10](#program-10-directed-weighted-graph-dwg) |
| 11 | Undirected Weighted Graph (UWG) | [Program 11](#program-11-undirected-weighted-graph-uwg) |
| 12 | BFS and DFS | [Program 12](#program-12-bfs-and-dfs) |
| 13 | Dijkstra Algorithm | [Program 13](#program-13-dijkstra-algorithm) |
| 14 | Bellman-Ford Algorithm | [Program 14](#program-14-bellman-ford-algorithm) |
| 15 | Prim's Algorithm | [Program 15](#program-15-prims-algorithm) |
| 16 | Kruskal's Algorithm | [Program 16](#program-16-kruskals-algorithm) |
| 17 | Plot Complexity Curves | [Program 17](#program-17-plot-complexity-curves) |
| 18 | Complexities Comparison Prim's and kruskal's Algorithms | [Program 18](#program-18-Comparison-of-Time-Complexities-of-Prim's-and-Kruskal's-Algorithms) |
| 19 | Complexities Comparison Dijkstra's and BellmanFord Algorithms | [Program 19](#program-19-Comparison-of-Time-Complexities-of-Dijkstra's-and-BellmanFord-Algorithms) |
| 20 | 0/1 Knapsack Solution | [Program 20](#program-20-0/1-Knapsack-Solution) |
| 21 | Fractional Knapsack Solution | [Program 21](#program-21-Fractional-Knapsack-Solution) |

<div style="page-break-after: always;"></div>

# Program 1: Linear Search

### Aim

To write a Python program to find the position of a target element using Linear Search.

### Program

```python
def linear_search(arr, target):
    for index, value in enumerate(arr):
        if value == target:
            return index
    return -1

if __name__ == "__main__":
    data = [12, 7, 25, 3, 18]
    target = 3
    result = linear_search(data, target)
    print("Array:", data)
    print("Target:", target)
    if result != -1:
        print("Element found at index:", result)
    else:
        print("Element not found")
```

### Sample Output

```text
Array: [12, 7, 25, 3, 18]
Target: 3
Element found at index: 3
```

### Time and Space Complexity

- Best Time: O(1)
- Average/Worst Time: O(n)
- Auxiliary Space: O(1)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 2: Binary Search

### Aim

To write a Python program to search for an element in a sorted list using Binary Search.

### Program

```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1

if __name__ == "__main__":
    data = [3, 7, 12, 18, 25, 31]
    target = 18
    result = binary_search(data, target)
    print("Sorted array:", data)
    print("Target:", target)
    if result != -1:
        print("Element found at index:", result)
    else:
        print("Element not found")
```

### Sample Output

```text
Sorted array: [3, 7, 12, 18, 25, 31]
Target: 18
Element found at index: 3
```

### Time and Space Complexity

- Best Time: O(1)
- Average/Worst Time: O(log n)
- Auxiliary Space: O(1)

**Note:** Binary Search requires the input list to be sorted.

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 3: Selection Sort

### Aim

To write a Python program to sort a list using Selection Sort.

### Program

```python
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
    data = [64, 25, 12, 22, 11]
    print("Original array:", data)
    print("Sorted array:", selection_sort(data.copy()))
```

### Sample Output

```text
Original array: [64, 25, 12, 22, 11]
Sorted array: [11, 12, 22, 25, 64]
```

### Time and Space Complexity

- Best/Average/Worst Time: O(n²)
- Auxiliary Space: O(1)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 4: Insertion Sort

### Aim

To write a Python program to sort a list using Insertion Sort.

### Program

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

if __name__ == "__main__":
    data = [5, 2, 4, 6, 1, 3]
    print("Original array:", data)
    print("Sorted array:", insertion_sort(data.copy()))
```

### Sample Output

```text
Original array: [5, 2, 4, 6, 1, 3]
Sorted array: [1, 2, 3, 4, 5, 6]
```

### Time and Space Complexity

- Best Time: O(n)
- Average/Worst Time: O(n²)
- Auxiliary Space: O(1)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 5: Bubble Sort

### Aim

To write a Python program to sort a list using Bubble Sort.

### Program

```python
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
    data = [5, 1, 4, 2, 8]
    print("Original array:", data)
    print("Sorted array:", bubble_sort(data.copy()))
```

### Sample Output

```text
Original array: [5, 1, 4, 2, 8]
Sorted array: [1, 2, 4, 5, 8]
```

### Time and Space Complexity

- Best Time: O(n) with early stopping
- Average/Worst Time: O(n²)
- Auxiliary Space: O(1)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 6: Merge Sort

### Aim

To write a Python program to sort a list using the Merge Sort algorithm.

### Program

```python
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
    data = [38, 27, 43, 3, 9, 82, 10]
    print("Original array:", data)
    print("Sorted array:", merge_sort(data))
```

### Sample Output

```text
Original array: [38, 27, 43, 3, 9, 82, 10]
Sorted array: [3, 9, 10, 27, 38, 43, 82]
```

### Time and Space Complexity

- Best/Average/Worst Time: O(n log n)
- Auxiliary Space: O(n)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 7: Quick Sort

### Aim

To write a Python program to sort a list using the Quick Sort algorithm.

### Program

```python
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
    data = [10, 7, 8, 9, 1, 5]
    print("Original array:", data)
    print("Sorted array:", quick_sort(data.copy()))
```

### Sample Output

```text
Original array: [10, 7, 8, 9, 1, 5]
Sorted array: [1, 5, 7, 8, 9, 10]
```

### Time and Space Complexity

- Best/Average Time: O(n log n)
- Worst Time: O(n²)
- Auxiliary Space: Average O(log n), worst O(n) recursion stack

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 8: Directed Graph (DG)

### Aim

To write a Python program to represent a directed graph using an adjacency list.

### Program

```python
def build_directed_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}

    for u, v in edges:
        graph[u].append(v)

    return graph

if __name__ == "__main__":
    vertices = [0, 1, 2, 3]
    edges = [(0, 1), (0, 2), (2, 3)]
    graph = build_directed_graph(vertices, edges)

    print("Directed Graph (Adjacency List):")
    for vertex in graph:
        print(f"{vertex} -> {graph[vertex]}")
```

### Sample Output

```text
Directed Graph (Adjacency List):
0 -> [1, 2]
1 -> []
2 -> [3]
3 -> []
```

### Time and Space Complexity

- Build Time: O(V + E)
- Space: O(V + E)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 9: Undirected Graph (UG)

### Aim

To write a Python program to represent an undirected graph using an adjacency list.

### Program

```python
def build_undirected_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}

    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    return graph

if __name__ == "__main__":
    vertices = [0, 1, 2, 3]
    edges = [(0, 1), (0, 2), (2, 3)]
    graph = build_undirected_graph(vertices, edges)

    print("Undirected Graph (Adjacency List):")
    for vertex in graph:
        print(f"{vertex} -> {graph[vertex]}")
```

### Sample Output

```text
Undirected Graph (Adjacency List):
0 -> [1, 2]
1 -> [0]
2 -> [0, 3]
3 -> [2]
```

### Time and Space Complexity

- Build Time: O(V + E)
- Space: O(V + E)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 10: Directed Weighted Graph (DWG)

### Aim

To write a Python program to represent a directed weighted graph using an adjacency list.

### Program

```python
def build_directed_weighted_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}

    for u, v, weight in edges:
        graph[u].append((v, weight))

    return graph

if __name__ == "__main__":
    vertices = ["A", "B", "C", "D"]
    edges = [("A", "B", 5), ("A", "C", 2), ("C", "D", 7)]
    graph = build_directed_weighted_graph(vertices, edges)

    print("Directed Weighted Graph (Adjacency List):")
    for vertex in graph:
        print(f"{vertex} -> {graph[vertex]}")
```

### Sample Output

```text
Directed Weighted Graph (Adjacency List):
A -> [('B', 5), ('C', 2)]
B -> []
C -> [('D', 7)]
D -> []
```

### Time and Space Complexity

- Build Time: O(V + E)
- Space: O(V + E)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 11: Undirected Weighted Graph (UWG)

### Aim

To write a Python program to represent an undirected weighted graph using an adjacency list.

### Program

```python
def build_undirected_weighted_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}

    for u, v, weight in edges:
        graph[u].append((v, weight))
        graph[v].append((u, weight))

    return graph

if __name__ == "__main__":
    vertices = ["A", "B", "C", "D"]
    edges = [("A", "B", 5), ("A", "C", 2), ("C", "D", 7)]
    graph = build_undirected_weighted_graph(vertices, edges)

    print("Undirected Weighted Graph (Adjacency List):")
    for vertex in graph:
        print(f"{vertex} -> {graph[vertex]}")
```

### Sample Output

```text
Undirected Weighted Graph (Adjacency List):
A -> [('B', 5), ('C', 2)]
B -> [('A', 5)]
C -> [('A', 2), ('D', 7)]
D -> [('C', 7)]
```

### Time and Space Complexity

- Build Time: O(V + E)
- Space: O(V + E)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 12: BFS and DFS

### Aim

To write a Python program to traverse an undirected graph using Breadth-First Search (BFS) and Depth-First Search (DFS).

### Program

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

if __name__ == "__main__":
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

    print("BFS Traversal:")
    graph.BFS(A)
    print("\nDFS Traversal:")
    graph.DFS(A)
    print()
```

### Sample Output

```text
BFS Traversal:
A B C D E
DFS Traversal:
A B D C E
```

### Time and Space Complexity

- Time for BFS and DFS: O(V + E)
- Auxiliary Space: O(V)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 13: Dijkstra Algorithm

### Aim

To write a Python program to find shortest distances from a source vertex in a directed graph with non-negative edge weights using Dijkstra's algorithm.

### Program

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

if __name__ == "__main__":
    graph = Graph()
    A = graph.add_node("A")
    B = graph.add_node("B")
    C = graph.add_node("C")
    D = graph.add_node("D")

    graph.add_edge(A, B, 4)
    graph.add_edge(A, C, 1)
    graph.add_edge(C, B, 2)
    graph.add_edge(B, D, 1)
    graph.add_edge(C, D, 5)

    distances = graph.dijkstra(A)
    print("Shortest distances from A:")
    for node, distance in distances.items():
        print(f"{node.data}: {distance if distance != float('inf') else 'Infinity'}")
```

### Sample Output

```text
Shortest distances from A:
A: 0
B: 3
C: 1
D: 4
```

### Time and Space Complexity

- Time: O(V² + E) for this implementation
- Auxiliary Space: O(V)

**Note:** Dijkstra's algorithm does not support negative edge weights.

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 14: Bellman-Ford Algorithm

### Aim

To write a Python program to find shortest distances from a source vertex when negative edge weights may exist and to detect reachable negative-weight cycles.

### Program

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
                if (distance[node] != float("inf")
                        and distance[node] + weight < distance[neighbor]):
                    print("Negative weight cycle detected!")
                    return None

        return distance

if __name__ == "__main__":
    graph = Graph()
    A = graph.add_node("A")
    B = graph.add_node("B")
    C = graph.add_node("C")
    D = graph.add_node("D")

    graph.add_edge(A, B, 4)
    graph.add_edge(A, C, 5)
    graph.add_edge(B, C, -2)
    graph.add_edge(C, D, 3)

    distances = graph.bellman_ford(A)
    if distances is not None:
        print("Shortest distances from A:")
        for node, distance in distances.items():
            print(f"{node.data}: {distance if distance != float('inf') else 'Infinity'}")
```

### Sample Output

```text
Shortest distances from A:
A: 0
B: 4
C: 2
D: 5
```

### Time and Space Complexity

- Time: O(VE)
- Auxiliary Space: O(V)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 15: Prim's Algorithm

### Aim

To write a Python program to find a Minimum Spanning Tree (MST) of a connected, undirected, weighted graph using Prim's algorithm.

### Program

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

if __name__ == "__main__":
    graph = Graph()
    A = graph.add_node("A")
    B = graph.add_node("B")
    C = graph.add_node("C")
    D = graph.add_node("D")
    E = graph.add_node("E")

    graph.add_edge(A, B, 2)
    graph.add_edge(A, C, 3)
    graph.add_edge(B, C, 1)
    graph.add_edge(B, D, 4)
    graph.add_edge(C, D, 5)
    graph.add_edge(C, E, 6)
    graph.add_edge(D, E, 2)

    mst, total_cost = graph.prim(A)
    print("Edges in the Minimum Spanning Tree:")
    for u, v, weight in mst:
        print(f"{u.data} -- {weight} -- {v.data}")
    print("Total Cost =", total_cost)
```

### Sample Output

```text
Edges in the Minimum Spanning Tree:
A -- 2 -- B
B -- 1 -- C
B -- 4 -- D
D -- 2 -- E
Total Cost = 9
```

### Time and Space Complexity

- Time: O(V² + E) for this implementation
- Auxiliary Space: O(V)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 16: Kruskal's Algorithm

### Aim

To write a Python program to find a Minimum Spanning Tree using Kruskal's algorithm and Disjoint Set Union (DSU).

### Program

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
            root_a = find(a)
            root_b = find(b)

            if root_a == root_b:
                return False

            if rank[root_a] < rank[root_b]:
                parent[root_a] = root_b
            elif rank[root_a] > rank[root_b]:
                parent[root_b] = root_a
            else:
                parent[root_b] = root_a
                rank[root_a] += 1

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

if __name__ == "__main__":
    graph = Graph()
    A = graph.add_node("A")
    B = graph.add_node("B")
    C = graph.add_node("C")
    D = graph.add_node("D")
    E = graph.add_node("E")

    graph.add_edge(A, B, 2)
    graph.add_edge(A, C, 3)
    graph.add_edge(B, C, 1)
    graph.add_edge(B, D, 4)
    graph.add_edge(C, D, 5)
    graph.add_edge(C, E, 6)
    graph.add_edge(D, E, 2)

    mst, total_cost = graph.kruskal()
    print("Edges in the Minimum Spanning Tree:")
    for u, v, weight in mst:
        print(f"{u.data} -- {weight} -- {v.data}")
    print("Total Cost =", total_cost)
```

### Sample Output

```text
Edges in the Minimum Spanning Tree:
B -- 1 -- C
A -- 2 -- B
D -- 2 -- E
B -- 4 -- D
Total Cost = 9
```

### Time and Space Complexity

- Time: O(E log E)
- Space: O(V + E)

[Back to Index](#index)

<div style="page-break-after: always;"></div>

# Program 17: Plot Complexity Curves

### Aim

To write a Python program to plot the growth of log(n), n, n log(n), and n² using Matplotlib.

### Program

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
plt.tight_layout()
plt.show()
```

### Sample Output

A line graph appears with four curves labelled log(n), n, n log(n), and n². The log(n) curve grows most slowly, while n² grows most rapidly among the plotted curves.

### Time and Space Complexity

- Time: O(n) to generate the value lists for n input points
- Space: O(n)

[Back to Index](#index)

# Program 18: Complexity Comparison of Prim's and Kruskal's Algorithms

### Aim

To compare the time complexities of Prim's and Kruskal's Minimum Spanning Tree (MST) algorithms using graphical representation.

### Program

```python
import matplotlib.pyplot as plt
import math

V = [10, 20, 30, 40, 50]

# Prim's Algorithm: O(V^2)
prim = [v**2 for v in V]

# Kruskal's Algorithm: O(E log E)
# Assuming a dense graph
E = [v * (v - 1) // 2 for v in V]
kruskal = [e * math.log2(e) for e in E]

plt.plot(V, prim, marker='o', label="Prim's O(V^2)")
plt.plot(V, kruskal, marker='s', label="Kruskal's O(E log E)")

plt.xlabel("Number of Vertices (V)")
plt.ylabel("Time Complexity")
plt.title("Prim's vs Kruskal's Algorithm")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
```

### Sample Output

A line graph appears comparing the theoretical time complexities of Prim's and Kruskal's algorithms for different numbers of vertices.

### Time and Space Complexity

**Prim's Algorithm**
- Time (Adjacency Matrix): O(V²)
- Time (Binary Heap + Adjacency List): O((V + E) log V)
- Auxiliary Space: O(V)

**Kruskal's Algorithm**
- Time: O(E log E)
- Auxiliary Space: O(V + E)

**Note:** Prim's algorithm is generally suitable for dense graphs, while Kruskal's algorithm is often suitable for sparse graphs.

[Back to Index](#index)


# Program 19: Complexity Comparison of Dijkstra's and Bellman-Ford Algorithms

### Aim

To compare the time complexities of Dijkstra's and Bellman-Ford shortest path algorithms using graphical representation.

### Program

```python
import matplotlib.pyplot as plt
import math

V = [10, 20, 30, 40, 50]

# Assuming a dense graph
E = [v * (v - 1) // 2 for v in V]

# Dijkstra's Algorithm: O((V+E) log V)
dijkstra = [
    (v + e) * math.log2(v)
    for v, e in zip(V, E)
]

# Bellman-Ford Algorithm: O(V*E)
bellman_ford = [
    v * e for v, e in zip(V, E)
]

plt.plot(V, dijkstra, marker='o',
         label="Dijkstra's O((V+E) log V)")

plt.plot(V, bellman_ford, marker='s',
         label="Bellman-Ford O(V*E)")

plt.xlabel("Number of Vertices (V)")
plt.ylabel("Time Complexity")
plt.title("Dijkstra's vs Bellman-Ford Algorithm")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
```

### Sample Output

A line graph appears comparing the theoretical time complexities of Dijkstra's and Bellman-Ford algorithms for different numbers of vertices.

### Time and Space Complexity

**Dijkstra's Algorithm**
- Time (Binary Heap): O((V + E) log V)
- Auxiliary Space: O(V + E)

**Bellman-Ford Algorithm**
- Time: O(V × E)
- Auxiliary Space: O(V)

**Note:** Dijkstra's algorithm does not support negative edge weights, whereas Bellman-Ford supports negative edge weights and can detect negative weight cycles.

[Back to Index](#index)



# Program 18: Complexity Comparison of Prim's and Kruskal's Algorithms

### Aim

To compare the time complexities of Prim's and Kruskal's Minimum Spanning Tree (MST) algorithms using graphical representation.

### Program

```python
import matplotlib.pyplot as plt
import math

V = [10, 20, 30, 40, 50]

# Prim's Algorithm: O(V^2)
prim = [v**2 for v in V]

# Kruskal's Algorithm: O(E log E)
# Assuming a dense graph
E = [v * (v - 1) // 2 for v in V]
kruskal = [e * math.log2(e) for e in E]

plt.plot(V, prim, marker='o', label="Prim's O(V^2)")
plt.plot(V, kruskal, marker='s', label="Kruskal's O(E log E)")

plt.xlabel("Number of Vertices (V)")
plt.ylabel("Time Complexity")
plt.title("Prim's vs Kruskal's Algorithm")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
```

### Sample Output

A line graph appears comparing the theoretical time complexities of Prim's and Kruskal's algorithms for different numbers of vertices. Both curves show their growth rates as the graph size increases.

### Time and Space Complexity

**Prim's Algorithm**
- Time (Adjacency Matrix): O(V²)
- Time (Binary Heap + Adjacency List): O((V + E) log V)
- Auxiliary Space: O(V)

**Kruskal's Algorithm**
- Time: O(E log E)
- Auxiliary Space: O(V + E)

**Note:** Prim's algorithm is generally suitable for dense graphs, while Kruskal's algorithm is often suitable for sparse graphs.

[Back to Index](#index)


# Program 19: Complexity Comparison of Dijkstra's and Bellman-Ford Algorithms

### Aim

To compare the time complexities of Dijkstra's and Bellman-Ford shortest path algorithms using graphical representation.

### Program

```python
import matplotlib.pyplot as plt
import math

V = [10, 20, 30, 40, 50]

# Assuming a dense graph
E = [v * (v - 1) // 2 for v in V]

# Dijkstra's Algorithm: O((V+E) log V)
dijkstra = [
    (v + e) * math.log2(v)
    for v, e in zip(V, E)
]

# Bellman-Ford Algorithm: O(V*E)
bellman_ford = [
    v * e for v, e in zip(V, E)
]

plt.plot(V, dijkstra, marker='o',
         label="Dijkstra's O((V+E) log V)")

plt.plot(V, bellman_ford, marker='s',
         label="Bellman-Ford O(V*E)")

plt.xlabel("Number of Vertices (V)")
plt.ylabel("Time Complexity")
plt.title("Dijkstra's vs Bellman-Ford Algorithm")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
```

### Sample Output

A line graph appears comparing the theoretical time complexities of Dijkstra's and Bellman-Ford algorithms for different numbers of vertices. Bellman-Ford shows faster growth for the dense graph used in this comparison.

### Time and Space Complexity

**Dijkstra's Algorithm**
- Time (Binary Heap): O((V + E) log V)
- Auxiliary Space: O(V + E)

**Bellman-Ford Algorithm**
- Time: O(V × E)
- Auxiliary Space: O(V)

**Note:** Dijkstra's algorithm does not support negative edge weights, whereas Bellman-Ford supports negative edge weights and can detect negative weight cycles.

[Back to Index](#index)


# Program 20: 0/1 Knapsack Solution

### Aim

To write a Python program to solve the 0/1 Knapsack problem using Dynamic Programming to maximize the total profit without exceeding the given capacity.

### Program

```python
def knapsack(weights, profits, capacity):
    n = len(weights)

    # Create DP table
    dp = [[0 for _ in range(capacity + 1)]
          for _ in range(n + 1)]

    # Build DP table
    for i in range(1, n + 1):
        for w in range(capacity + 1):

            if weights[i - 1] <= w:
                dp[i][w] = max(
                    profits[i - 1] +
                    dp[i - 1][w - weights[i - 1]],
                    dp[i - 1][w]
                )
            else:
                dp[i][w] = dp[i - 1][w]

    # Find selected items
    w = capacity
    selected = []

    for i in range(n, 0, -1):
        if dp[i][w] != dp[i - 1][w]:
            selected.append(i)
            w -= weights[i - 1]

    selected.reverse()

    print("Selected Items:", selected)
    print("Maximum Profit:", dp[n][capacity])


if __name__ == "__main__":
    weights = [10, 20, 30]
    profits = [60, 100, 120]
    capacity = 50

    print("Weights:", weights)
    print("Profits:", profits)
    print("Capacity:", capacity)

    knapsack(weights, profits, capacity)
```

### Sample Output

```
Weights: [10, 20, 30]
Profits: [60, 100, 120]
Capacity: 50
Selected Items: [2, 3]
Maximum Profit: 220
```

### Time and Space Complexity

- Best Time: O(n × W)
- Average Time: O(n × W)
- Worst Time: O(n × W)
- Auxiliary Space: O(n × W)

Where:

- n = Number of items
- W = Knapsack capacity

**Note:** In 0/1 Knapsack, each item can either be selected completely or not selected at all. An item cannot be divided into fractions.

[Back to Index](#index)


# Program 21: Fractional Knapsack Solution

### Aim

To write a Python program to solve the Fractional Knapsack problem using the Greedy Algorithm to maximize the total profit within the given capacity.

### Program

```python
def fractional_knapsack(weights, profits, capacity):

    n = len(weights)

    # Calculate profit/weight ratio
    items = []

    for i in range(n):
        ratio = profits[i] / weights[i]
        items.append((ratio, weights[i], profits[i], i + 1))

    # Sort items by descending ratio
    items.sort(reverse=True)

    total_profit = 0
    total_weight = 0

    print("\nSelected Items:")

    for ratio, weight, profit, item_no in items:

        if capacity >= weight:
            # Take complete item
            capacity -= weight
            total_weight += weight
            total_profit += profit

            print("Item:", item_no,
                  "Fraction: 1",
                  "Profit:", profit)

        else:
            # Take fractional item
            fraction = capacity / weight

            total_profit += profit * fraction
            total_weight += capacity

            print("Item:", item_no,
                  "Fraction:", round(fraction, 2),
                  "Profit:", round(profit * fraction, 2))

            capacity = 0
            break

    print("\nTotal Weight:", total_weight)
    print("Maximum Profit:", round(total_profit, 2))


# Main Program
n = int(input("Enter number of items: "))

weights = []
profits = []

for i in range(n):
    weights.append(float(input("Enter weight: ")))
    profits.append(float(input("Enter profit: ")))

capacity = float(input("Enter knapsack capacity: "))

fractional_knapsack(weights, profits, capacity)
```

### Sample Output

```
Enter number of items: 3
Enter weight: 10
Enter profit: 60
Enter weight: 20
Enter profit: 100
Enter weight: 30
Enter profit: 120
Enter knapsack capacity: 50

Selected Items:
Item: 1 Fraction: 1 Profit: 60.0
Item: 2 Fraction: 1 Profit: 100.0
Item: 3 Fraction: 0.67 Profit: 80.0

Total Weight: 50.0
Maximum Profit: 240.0
```

### Time and Space Complexity

- Best Time: O(n log n)
- Average Time: O(n log n)
- Worst Time: O(n log n)
- Auxiliary Space: O(n)

Where:

- n = Number of items

**Note:** In Fractional Knapsack, items can be divided into fractions. The greedy approach selects items in decreasing order of their profit-to-weight ratio.

[Back to Index](#index)

