# Mody University of Science and Technology

## School of Engineering and Technology, Lakshmangarh, Rajasthan

# Python Programming Lab: Lab Record

| | |
|---|---|
| **Student Name** | Avani Gautam |
| **Enrollment Number** | 240026 |
| **Faculty Name** | Dr. P. K. Bishnoi |

---

## Index

| S. No. | Program | Link |
|:---:|---|:---:|
| 1 | Finding Execution Time | [Program 1](#program-1-finding-execution-time) |
| 2 | Finding Memory Used | [Program 2](#program-2-finding-memory-used) |
| 3 | Creating Graph | [Program 3](#program-3-creating-graph) |
| 4 | Multiple Graph | [Program 4](#program-4-multiple-graph) |
| 5 | Illustrate Undirected Graph | [Program 5](#program-5-undirected-graph) |
| 6 | Illustrate Directed Graph | [Program 6](#program-6-directed-graph) |
| 7 | Illustrate Undirected Weighted Graph | [Program 7](#program-7-undirected-weighted-graph) |
| 8 | Illustrate Directed Weighted Graph | [Program 8](#program-8-directed-weighted-graph) |
| 9 | Implementing BFS | [Program 9](#program-9-breadth-first-search-bfs) |
| 10 | Implementing DFS | [Program 10](#program-10-depth-first-search-dfs) |
| 11 | Implementing Dijkstra Function | [Program 11](#program-11-dijkstra-function) |
| 12 | Implementing Bellman-Ford | [Program 12](#program-12-bellman-ford) |
| 13 | Implementing Knapsack | [Program 13](#program-13-knapsack) |
| 14 | Implementing Fractional Knapsack | [Program 14](#program-14-fractional-knapsack) |
| 15 | Implementing Prim's Algorithm | [Program 15](#program-15-prims-algorithm) |
| 16 | Implementing Kruskal's Algorithm | [Program 16](#program-16-kruskals-algorithm) |
| 17 | Implementing Binary Search Tree (BST) | [Program 17](#program-17-binary-search-tree-bst) |
| 18 | Implementing Floyd-Warshall Algorithm | [Program 18](#program-18-floyd-warshall-algorithm) |
| 19 | Implementing Fibonacci Series using Dynamic Programming (DP) | [Program 19](#program-19-fibonacci-series-using-dynamic-programming-dp) |
| 20 | Implementing Fibonacci Series using Recursion | [Program 20](#program-20-fibonacci-series-using-recursion) |

---

## Program 1: Finding Execution Time

### Aim
To write a Python program to find execution time.

### Program
```python
import time

start = time.time()

# Program
for i in range(1000000):
    pass

end = time.time()

print("Execution Time:", end - start, "seconds")
```

### Sample Output
![Program 1 Output](images/program1.png)

[Back to Index](#index)

---

## Program 2: Finding Memory Used

### Aim
To write a Python program to find the memory used.

### Program
```python
import tracemalloc

tracemalloc.start()

# Program
a = [i for i in range(100000)]

current, peak = tracemalloc.get_traced_memory()

print("Current Memory:", current, "bytes")
print("Peak Memory:", peak, "bytes")

tracemalloc.stop()
```

### Sample Output
![Program 2 Output](images/program2.png)

[Back to Index](#index)

---

## Program 3: Creating Graph

### Aim
To write a Python program to create a graph.

### Program
```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 15, 30, 25]

plt.plot(x, y)
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Simple Line Graph")
plt.show()
```

### Sample Output
![Program 3 Output](images/program3.png)

[Back to Index](#index)

---

## Program 4: Multiple Graph

### Aim
To write a Python program to create multiple graphs.

### Program
```python
import matplotlib.pyplot as plt
import math

x = [1, 2, 3, 4, 5]
y1 = [math.log(i) for i in x]
y2 = [i for i in x]
y3 = [i * math.log(i) for i in x]
y4 = [i * i for i in x]

plt.plot(x, y1, marker='o', label="log n")
plt.plot(x, y2, marker='o', label="n")
plt.plot(x, y3, marker='o', label="n log n")
plt.plot(x, y4, marker='o', label="n^2")

plt.title("Line Graph")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.legend()
plt.grid(True)
plt.show()
```

### Sample Output
![Program 4 Output](images/program4.png)

[Back to Index](#index)

---

## Program 5: Undirected Graph

### Aim
To write a Python program to create an undirected graph.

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

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")

            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")

            print()


# Main program
g = Graph()

a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

g.add_edge(a, b)
g.add_edge(a, c)
g.add_edge(b, d)
g.add_edge(c, d)

g.print_graph()
```

### Sample Output
![Program 5 Output](images/program5.png)

[Back to Index](#index)

---

## Program 6: Directed Graph

### Aim
To write a Python program to create a directed graph.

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

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")

            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")

            print()


# Main program
g = Graph()

a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

g.add_edge(a, b)
g.add_edge(a, c)
g.add_edge(b, d)
g.add_edge(c, d)

g.print_graph()
```

### Sample Output
![Program 6 Output](images/program6.png)

[Back to Index](#index)

---

## Program 7: Undirected Weighted Graph

### Aim
To write a Python program to create an undirected weighted graph.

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

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")

            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")

            print()


# Main program
g = Graph()

a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

g.add_edge(a, b, 5)
g.add_edge(a, c, 3)
g.add_edge(b, d, 2)
g.add_edge(c, d, 4)

g.print_graph()
```

### Sample Output
![Program 7 Output](images/program7.png)

[Back to Index](#index)

---

## Program 8: Directed Weighted Graph

### Aim
To write a Python program to create a directed weighted graph.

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

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")

            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")

            print()


# Main program
g = Graph()

a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

g.add_edge(a, b, 5)
g.add_edge(a, c, 3)
g.add_edge(b, d, 2)
g.add_edge(c, d, 4)

g.print_graph()
```

### Sample Output
![Program 8 Output](images/program8.png)

[Back to Index](#index)

---

## Program 9: Breadth-First Search (BFS)

### Aim
To write a Python program to implement Breadth-First Search (BFS).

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
        visited = set()
        queue = deque([start])
        visited.add(start)

        while queue:
            node = queue.popleft()
            print(node.data, end=" ")

            for neighbor in node.neighbors:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)


# Main program
g = Graph()

a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

g.add_edge(a, b)
g.add_edge(a, c)
g.add_edge(b, d)
g.add_edge(c, d)

print("BFS Traversal:")
g.BFS(a)
```

### Sample Output
![Program 9 Output](images/program9.png)

[Back to Index](#index)

---

## Program 10: Depth-First Search (DFS)

### Aim
To write a Python program to implement Depth-First Search (DFS).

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

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def DFS(self, start, visited=None):
        if visited is None:
            visited = set()

        visited.add(start)
        print(start.data, end=" ")

        for neighbor in start.neighbors:
            if neighbor not in visited:
                self.DFS(neighbor, visited)


# Main program
g = Graph()

a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

g.add_edge(a, b)
g.add_edge(a, c)
g.add_edge(b, d)
g.add_edge(c, d)

print("DFS Traversal:")
g.DFS(a)
```

### Sample Output
![Program 10 Output](images/program10.png)

[Back to Index](#index)

---

## Program 11: Dijkstra Function

### Aim
To write a Python program to illustrate the Dijkstra function.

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
        distance = {}

        # Step 1: Initialize distances
        for node in self.nodes:
            distance[node] = float('inf')

        distance[source] = 0
        visited = set()

        # Step 2: Find shortest distances
        while len(visited) < len(self.nodes):
            current = None
            min_distance = float('inf')

            for node in self.nodes:
                if node not in visited and distance[node] < min_distance:
                    min_distance = distance[node]
                    current = node

            if current is None:
                break

            visited.add(current)

            # Step 3: Update neighbor distances
            for neighbor, weight in current.neighbors:
                if neighbor not in visited:
                    new_distance = distance[current] + weight

                    if new_distance < distance[neighbor]:
                        distance[neighbor] = new_distance

        return distance


# Main program
g = Graph()

a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

g.add_edge(a, b, 4)
g.add_edge(a, c, 1)
g.add_edge(c, b, 2)
g.add_edge(b, d, 1)
g.add_edge(c, d, 5)

distances = g.dijkstra(a)

print("Shortest distances from A:")
for node, dist in distances.items():
    print(node.data, ":", dist)
```

### Sample Output
![Program 11 Output](images/program11.png)

[Back to Index](#index)

---

## Program 12: Bellman-Ford

### Aim
To write a Python program to illustrate the Bellman-Ford algorithm.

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
        # Step 1: Initialize distances
        distance = {}

        for node in self.nodes:
            distance[node] = float('inf')

        distance[source] = 0

        # Step 2: Relax all edges V-1 times
        for i in range(len(self.nodes) - 1):
            updated = False

            for node in self.nodes:
                for neighbor, weight in node.neighbors:
                    if distance[node] != float('inf'):
                        new_distance = distance[node] + weight

                        if new_distance < distance[neighbor]:
                            distance[neighbor] = new_distance
                            updated = True

            if not updated:
                break

        # Step 3: Check for negative-weight cycle
        for node in self.nodes:
            for neighbor, weight in node.neighbors:
                if distance[node] != float('inf'):
                    if distance[node] + weight < distance[neighbor]:
                        print("Negative weight cycle detected!")
                        return None

        return distance


# Main program
g = Graph()

a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

g.add_edge(a, b, 4)
g.add_edge(a, c, 5)
g.add_edge(b, c, -2)
g.add_edge(b, d, 6)
g.add_edge(c, d, 3)

distances = g.bellman_ford(a)

if distances is not None:
    print("Shortest distances from A:")
    for node, dist in distances.items():
        print(node.data, ":", dist)
```

### Sample Output
![Program 12 Output](images/program12.png)

[Back to Index](#index)

---

## Program 13: Knapsack

### Aim
To write a Python program to illustrate the Knapsack problem using a greedy approach.

### Program
```python
def greedy_knapsack(weights, profits, capacity):

    n = len(weights)

    # Calculate profit/weight ratio
    items = []

    for i in range(n):
        ratio = profits[i] / weights[i]
        items.append((ratio, weights[i], profits[i], i + 1))

    # Sort items in decreasing order of ratio
    items.sort(key=lambda x: x[0], reverse=True)

    total_profit = 0
    total_weight = 0

    print("\nSelected Items:")

    # Select items according to greedy approach
    for ratio, weight, profit, item_no in items:

        if total_weight + weight <= capacity:

            total_weight += weight
            total_profit += profit

            print("Item:", item_no,
                  "Weight:", weight,
                  "Profit:", profit)

    print("\nTotal Weight:", total_weight)
    print("Total Profit:", total_profit)


# Main Program
n = int(input("Enter number of items: "))

weights = []
profits = []

for i in range(n):
    print("\nItem", i + 1)

    w = float(input("Enter weight: "))
    p = float(input("Enter profit: "))

    weights.append(w)
    profits.append(p)

capacity = float(input("\nEnter knapsack capacity: "))

greedy_knapsack(weights, profits, capacity)
```

### Sample Output
![Program 13 Output](images/program13.png)

[Back to Index](#index)

---

## Program 14: Fractional Knapsack

### Aim
To write a Python program to illustrate the Fractional Knapsack problem.

### Program
```python
def fractional_knapsack(weights, profits, capacity):

    n = len(weights)

    # Calculate profit/weight ratio
    items = []

    for i in range(n):
        ratio = profits[i] / weights[i]
        items.append((ratio, weights[i], profits[i], i + 1))

    # Sort items in decreasing order of ratio
    items.sort(key=lambda x: x[0], reverse=True)

    total_profit = 0
    total_weight = 0

    print("\nSelected Items:")

    # Select items using greedy approach
    for ratio, weight, profit, item_no in items:

        if capacity == 0:
            break

        if weight <= capacity:

            # Take complete item
            capacity -= weight
            total_weight += weight
            total_profit += profit

            print("Item:", item_no,
                  "Fraction: 1",
                  "Profit:", profit)

        else:

            # Take fractional part of item
            fraction = capacity / weight

            total_profit += profit * fraction
            total_weight += capacity

            print("Item:", item_no,
                  "Fraction:", round(fraction, 2),
                  "Profit:", round(profit * fraction, 2))

            capacity = 0
            break

    print("\nTotal Weight:", round(total_weight, 2))
    print("Maximum Profit:", round(total_profit, 2))


# Main Program
n = int(input("Enter number of items: "))

weights = []
profits = []

for i in range(n):
    print("\nItem", i + 1)

    w = float(input("Enter weight: "))
    p = float(input("Enter profit: "))

    if w <= 0 or p < 0:
        print("Invalid weight or profit!")
        exit()

    weights.append(w)
    profits.append(p)

capacity = float(input("\nEnter knapsack capacity: "))

if capacity < 0:
    print("Invalid capacity!")
else:
    fractional_knapsack(weights, profits, capacity)
```

### Sample Output
![Program 14 Output](images/program14.png)

[Back to Index](#index)

---

## Program 15: Prim's Algorithm

### Aim
To write a Python program to implement Prim's algorithm.

### Program
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    # Add a node to the graph
    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    # Add an undirected weighted edge
    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def prim(self, source):

        visited = set()
        visited.add(source)

        mst = []
        total_cost = 0

        while len(visited) < len(self.nodes):

            min_weight = float('inf')
            selected_edge = None

            # Check all edges from visited nodes
            for node in visited:

                for neighbor, weight in node.neighbors:

                    if neighbor not in visited:

                        if weight < min_weight:
                            min_weight = weight
                            selected_edge = (node, neighbor, weight)

            # Stop if graph is disconnected
            if selected_edge is None:
                break

            node1, node2, weight = selected_edge

            mst.append((node1, node2, weight))
            total_cost += weight

            visited.add(node2)

        return mst, total_cost


graph = Graph()

# Create nodes
A = graph.add_node('A')
B = graph.add_node('B')
C = graph.add_node('C')
D = graph.add_node('D')
E = graph.add_node('E')

# Add weighted edges
graph.add_edge(A, B, 2)
graph.add_edge(A, C, 3)
graph.add_edge(B, C, 1)
graph.add_edge(B, D, 4)
graph.add_edge(C, D, 5)
graph.add_edge(C, E, 6)
graph.add_edge(D, E, 2)

# Run Prim's Algorithm
mst, total_cost = graph.prim(A)

# Display Minimum Spanning Tree
print("\n===== PRIM'S ALGORITHM =====")

print("\nMinimum Spanning Tree Edges:")

for node1, node2, weight in mst:
    print(node1.data, "--", node2.data, ":", weight)

print("\nTotal Minimum Cost:", total_cost)
```

### Sample Output
![Program 15 Output](images/program15.png)

[Back to Index](#index)

---

## Program 16: Kruskal's Algorithm

### Aim
To write a Python program to implement Kruskal's algorithm.

### Program
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    # Add a node
    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    # Add an undirected weighted edge
    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def kruskal(self):

        edges = []

        # Collect all edges
        for node in self.nodes:
            for neighbor, weight in node.neighbors:

                # Avoid duplicate edges
                if self.nodes.index(node) < self.nodes.index(neighbor):
                    edges.append((weight, node, neighbor))

        # Sort edges by weight
        edges.sort(key=lambda edge: edge[0])

        # Initially every node is its own parent
        parent = {}

        for node in self.nodes:
            parent[node] = node

        # Find root of a node
        def find(node):
            if parent[node] != node:
                parent[node] = find(parent[node])

            return parent[node]

        # Join two sets
        def union(node1, node2):

            root1 = find(node1)
            root2 = find(node2)

            if root1 != root2:
                parent[root2] = root1
                return True

            return False

        mst = []
        total_cost = 0

        # Select edges with minimum weight
        for weight, node1, node2 in edges:

            if union(node1, node2):

                mst.append((node1, node2, weight))
                total_cost += weight

            # MST contains V-1 edges
            if len(mst) == len(self.nodes) - 1:
                break

        return mst, total_cost


graph = Graph()

# Create nodes
A = graph.add_node('A')
B = graph.add_node('B')
C = graph.add_node('C')
D = graph.add_node('D')
E = graph.add_node('E')

# Add weighted edges
graph.add_edge(A, B, 2)
graph.add_edge(A, C, 3)
graph.add_edge(B, C, 1)
graph.add_edge(B, D, 4)
graph.add_edge(C, D, 5)
graph.add_edge(C, E, 6)
graph.add_edge(D, E, 2)

# Run Kruskal's Algorithm
mst, total_cost = graph.kruskal()

# Display Minimum Spanning Tree
print("\n===== KRUSKAL'S ALGORITHM =====")

print("\nMinimum Spanning Tree Edges:")

for node1, node2, weight in mst:
    print(node1.data, "--", node2.data, ":", weight)

print("\nTotal Minimum Cost:", total_cost)
```

### Sample Output
![Program 16 Output](images/program16.png)

[Back to Index](#index)

---

## Program 17: Binary Search Tree (BST)

### Aim
To write a Python program to implement a Binary Search Tree (BST).

### Program
```python
# Create Node class
class Node:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None


# Create Tree class
class Tree:
    def __init__(self):
        self.root = None

    # Insert a new node
    def insert(self, data):
        new_node = Node(data)

        if self.root is None:
            self.root = new_node
        else:
            self._insert_node(self.root, new_node)

    # Insert node at correct position
    def _insert_node(self, current, new_node):

        if new_node.data < current.data:

            if current.left is None:
                current.left = new_node
            else:
                self._insert_node(current.left, new_node)

        else:

            if current.right is None:
                current.right = new_node
            else:
                self._insert_node(current.right, new_node)

    # Inorder Traversal (Left, Root, Right)
    def inorder(self, node):

        if node:
            self.inorder(node.left)

            print(node.data, end=" ")

            self.inorder(node.right)

    # Display the tree
    def display(self):
        self.inorder(self.root)
        print()


# Create a tree
tree = Tree()

# Insert elements
tree.insert(50)
tree.insert(30)
tree.insert(70)
tree.insert(20)
tree.insert(40)
tree.insert(60)
tree.insert(80)

# Display Inorder Traversal
print("Inorder Traversal:")
tree.display()
```

### Sample Output
![Program 17 Output](images/program17.png)

[Back to Index](#index)

---

## Program 18: Floyd-Warshall Algorithm

### Aim
To write a Python program to implement the Floyd-Warshall algorithm using a distance matrix.

### Program
```python
# Infinity represents no direct connection
INF = float('inf')

# Initial Distance Matrix
dist = [
    [0,   5,   INF, 10],
    [INF, 0,   3,   INF],
    [INF, INF, 0,   1],
    [INF, INF, INF, 0]
]

# Number of vertices
n = len(dist)

# Floyd-Warshall Algorithm
for k in range(n):

    for i in range(n):

        for j in range(n):

            # Update shortest distance
            dist[i][j] = min(
                dist[i][j],
                dist[i][k] + dist[k][j]
            )

# Display shortest distance matrix
print("===== FLOYD-WARSHALL ALGORITHM =====")

print("\nShortest Distance Matrix:\n")

for row in dist:
    for value in row:

        if value == INF:
            print("INF", end="\t")
        else:
            print(value, end="\t")

    print()
```

### Sample Output
![Program 18 Output](images/program18.png)

[Back to Index](#index)

---

## Program 19: Fibonacci Series using Dynamic Programming (DP)

### Aim
To write a Python program to show the Fibonacci series using Dynamic Programming (DP).

### Program
```python
def fib(n):

    # Handle invalid input
    if n < 0:
        print("Please enter a non-negative number.")
        return None

    # Create DP array
    dp = [0] * (n + 1)

    # Base cases
    if n >= 1:
        dp[1] = 1

    # Calculate Fibonacci numbers
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]


n = 5

result = fib(n)

print("Fibonacci number at position", n, "is:", result)
```

### Sample Output
![Program 19 Output](images/program19.png)

[Back to Index](#index)

---

## Program 20: Fibonacci Series using Recursion

### Aim
To write a Python program to show the Fibonacci series using recursion.

### Program
```python
def fib(n):

    # Base condition
    if n < 0:
        return "Invalid input"

    if n <= 1:
        return n

    # Recursive call
    return fib(n - 1) + fib(n - 2)


n = 5

print("Fibonacci number at position", n, "is:", fib(n))
```

### Sample Output
![Program 20 Output](images/program20.png)

[Back to Index](#index)
