<div align="center">

# MODY UNIVERSITY OF SCIENCE AND TECHNOLOGY

## School of Engineering and Technology

<br>

<img width="154" height="157" alt="Mody_University_logo" src="https://github.com/user-attachments/assets/11e32514-7869-4f2d-afc9-b45171b58488" />


<br>

# PYTHON PROGRAMMING LAB

### LAB RECORD

<br><br>

**Student Name:** Hanshika Mukati 
**Enrollment Number:** 240041

<br>

**Faculty Name:** Dr. P. K. Bishnoi

<br><br>

**Mody University of Science and Technology**
**School of Engineering and Technology**
Lakshmangarh, Rajasthan

</div>

---

<div style="page-break-after: always;"></div>

# INDEX

<table style="width:100%; border-collapse:collapse;">
  <tr>
    <th style="width:10%;">S. No.</th>
    <th style="width:65%;">Program</th>
    <th style="width:25%;">Link</th>
  </tr>

  <tr>
    <td>1</td>
    <td>Finding Execution time</td>
    <td><a href="#program-1-Finding-Execution-Time">Program 1</a></td>
  </tr>

  <tr>
    <td>2</td>
    <td>Finding Memory Used</td>
    <td><a href="#program-2-Finding-Memory-Used">Program 2</a></td>
  </tr>

  <tr>
    <td>3</td>
    <td>Creating Graph</td>
    <td><a href="#program-3-Create-Graph">Program 3</a></td>
  </tr>

  <tr>
    <td>4</td>
    <td>Multiple Graph</td>
    <td><a href="#program-4-Mutliple-Graph">Program 4</a></td>
  </tr>

  <tr>
    <td>5</td>
    <td>Illustrate Undirected Graph</td>
    <td><a href="#program-5-Undirected-Graph">Program 5</a></td>
  </tr>

  <tr>
    <td>6</td>
    <td>Illustrate Directed Graph</td>
    <td><a href="#program-6-Directed-Graph">Program 6</a></td>
  </tr>

  <tr>
    <td>7</td>
    <td>Illustrate Undirected Weighted Graph</td>
    <td><a href="#program-7-Undirected-Weighted-Graph">Program 7</a></td>
  </tr>

  <tr>
    <td>8</td>
    <td>Illustrate Directed Weighted Graph</td>
    <td><a href="#program-8-Undirected-Weighted-Graph">Program 8</a></td>
  </tr>

  <tr>
    <td>9</td>
    <td>Implementing BFS</td>
    <td><a href="#program-9-Breadth-first Search(BFS)">Program 9</a></td>
  </tr>

  <tr>
    <td>10</td>
    <td>Implementing DFS</td>
    <td><a href="#program-10-DFS">Program 10</a></td>
  </tr>

  <tr>
    <td>11</td>
    <td>Implementing Dijkstra Function</td>
    <td><a href="#program-11-Dijkstra-Function">Program 11</a></td>
  </tr>

  <tr>
    <td>12</td>
    <td>Implementing Bell-Man Ford</td>
    <td><a href="#program-12-Bell-Man-Ford">Program 12</a></td>
  </tr>

  <tr>
    <td>13</td>
    <td>Implementing knapsack</td>
    <td><a href="#program-13-Knapsack">Program 13</a></td>
  </tr>

  <tr>
    <td>14</td>
    <td>Implementing fractional knapsack</td>
    <td><a href="#program-14-Fractional-Knapsack">Program 14</a></td>
  </tr>

  <tr>
    <td>15</td>
    <td>Implementing Prim's Algorithm</td>
    <td><a href="#program-15-Prim's-Algorithm">Program 15</a></td>
  </tr>

  <tr>
    <td>16</td>
    <td>Implementing Kruskal Algorithm</td>
    <td><a href="#program-16-Kruskal-Algorithm">Program 16</a></td>
  </tr>

  <tr>
    <td>17</td>
    <td>Implementing Binary Search Tree (BST)</td>
    <td><a href="#program-17-Binary-Search-Tree">Program 17</a></td>
  </tr>

  <tr>
    <td>18</td>
    <td>Implementing Floyd-Warshall Algorithm</td>
    <td><a href="#program-18-Floyd-Warshall-Algorithm">Program 18</a></td>
  </tr>
  
  <tr>
    <td>19</td>
    <td>Implementing Fibonacci Series using Dynamic Programming (DP)</td>
    <td><a href="#program-19-Fibonacci-Series-using-Dynamic-Programming-(DP)">Program 19</a></td>
  </tr>

  <tr>
    <td>20</td>
    <td>Implementing Fibonacci Series using Recursion</td>
    <td><a href="#program-20-Fibonacci-Series-using-Recursion">Program 20</a></td>
  </tr>
</table>


---

<div style="page-break-after: always;"></div>

# Program 1: Finding Execution Time

## Aim

To write a Python program to find execution time.

## Program

```import time

start = time.time()

# Program
for i in range(1000000):
    pass

end = time.time()

print("Execution Time:", end - start, "seconds")
```

## Sample Output

<img width="693" height="152" alt="image" src="https://github.com/user-attachments/assets/ee849877-912c-418f-88ac-c3dff378dd4c" />


[Back to Index](#index)

---

<div style="page-break-after: always;"></div>

# Program 2: Finding Memory Used

## Aim

To write a Python program to find the memory used.

## Program

```import tracemalloc

tracemalloc.start()

# Program
a = [i for i in range(100000)]

current, peak = tracemalloc.get_traced_memory()

print("Current Memory:", current, "bytes")
print("Peak Memory:", peak, "bytes")

tracemalloc.stop()
```

## Sample Output

<img width="451" height="162" alt="image" src="https://github.com/user-attachments/assets/8f68df16-5a56-4734-b7b5-002ec768c887" />

[Back to Index](#index)

---

<div style="page-break-after: always;"></div>

# Program 3: Create Graph

## Aim

To write a Python program to create a Graph.

## Program

```
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 15, 30, 25]

plt.plot(x, y)
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Simple Line Graph")
plt.show()
```

## Sample Output

<img width="782" height="663" alt="image" src="https://github.com/user-attachments/assets/d81437bd-ecea-4a98-a952-bcfb0063e43d" />


[Back to Index](#index)

---

<div style="page-break-after: always;"></div>

# Program 4: Multiple Graph

## Aim

To write a Python program to create multiple graph.

## Program

```
import matplotlib.pyplot as plt
import math
x = [1, 2, 3, 4, 5]
y = [10, 15, 13, 17, 20]
y1=[math.log(i) for i in x]
y2=[i for i in x]
y3=[i*math.log(i) for i in x]
y4=[i*i for i in x]
plt.plot(x, y1, marker='o')
plt.plot(x, y2, marker='o')
plt.plot(x, y3, marker='o')
plt.plot(x, y4, marker='o')
plt.title("Line Graph")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.grid(True)
plt.show()
```

## Sample Output

<img width="348" height="291" alt="image" src="https://github.com/user-attachments/assets/1b568757-6115-45e8-a97a-bbc3f100eb50" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 5: Undirected Graph

## Aim

To write a Python program to create a Undirected Graph.

## Program

```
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

## Sample Output

<img width="461" height="167" alt="image" src="https://github.com/user-attachments/assets/47d30b6d-b256-4859-80e6-ad1932cedd69" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 6: Directed Graph

## Aim

To write a Python program to create a Directed Graph.

## Program

```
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

## Sample Output

<img width="527" height="155" alt="image" src="https://github.com/user-attachments/assets/81fa18d3-7739-4851-921c-ddbb664dd4f3" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 7: Undirected Weighted Graph
## Aim

To write a Python program to create a undirected weighted Graph.

## Program

```class Node:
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

## Sample Output

<img width="492" height="208" alt="image" src="https://github.com/user-attachments/assets/9b05d70c-abbe-4b4f-a239-1c34f61900bc" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 8: Directed Weighted Graph
## Aim

To write a Python program to create a Directed Weighted Graph.

## Program

```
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

## Sample Output
<img width="532" height="162" alt="image" src="https://github.com/user-attachments/assets/29eb1dec-4862-4da5-bfab-9ee5670a65ca" />




[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 9: Breadth-first Search(BFS) 

## Aim

To write a Python program to implement Breadth-first Search(BFS).

## Program

```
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

## Sample Output

<img width="516" height="115" alt="image" src="https://github.com/user-attachments/assets/08e79acb-72cb-48cd-b793-16f811723ed9" />



[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 10: DFS

## Aim

To write a Python program to implement a DFS.

## Program

```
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

## Sample Output

<img width="503" height="152" alt="image" src="https://github.com/user-attachments/assets/c6c02fdd-b724-433b-a257-b28bbb20ade4" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 11: Dijkstra Function

## Aim

To write a Python program to illustrate dijkstra function.

## Program

```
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

## Sample Output
<img width="387" height="197" alt="image" src="https://github.com/user-attachments/assets/93465aae-17cf-4aa2-8ba1-3a74c74d2993" />



[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 12: Bell-Man Ford

## Aim

To write a Python program to illustrate Bell-Man Ford.

## Program

```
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

## Sample Output

<img width="461" height="177" alt="image" src="https://github.com/user-attachments/assets/01244dac-7e4d-4aa9-963c-da1f452db4c1" />



[Back to Index](#index)

---

<div style="page-break-after: always;"></div>



# Program 13: Knapsack

## Aim

To write a Python program to illustrate Knapsack.

## Program

```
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

## Sample Output

<img width="577" height="282" alt="image" src="https://github.com/user-attachments/assets/c92ab384-14ad-4b2b-b317-9ae52720ad05" />


[Back to Index](#index)


---
<div style="page-break-after: always;"></div>



# Program 14: Fractional Knapsack

## Aim

To write a Python program to illustrate Fractional Knapsack.

## Program

```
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

## Sample Output

<img width="406" height="270" alt="image" src="https://github.com/user-attachments/assets/684141b0-ef85-4ba0-af75-8de125322674" />


[Back to Index](#index)


---
<div style="page-break-after: always;"></div>



# Program 15: Prims Algorithm

## Aim

To write a Python program to implement prims algorithm.

## Program

```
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

## Sample Output

<img width="726" height="296" alt="image" src="https://github.com/user-attachments/assets/2e7e12a7-2ca2-4ed6-ac97-87d68275f0c9" />



[Back to Index](#index)

---

<div style="page-break-after: always;"></div>

# Program 16: Kruskal Algorithm

## Aim

To write a Python program to implement Krushal Algorithm.

## Program

```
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

## Sample Output

<img width="726" height="230" alt="image" src="https://github.com/user-attachments/assets/30a91076-8ad6-40e7-84d5-c83040e7eaf4" />

[Back to Index](#index)

---

<div style="page-break-after: always;"></div>


# Program 17: Binary Search Tree(BST)

## Aim

To write a Python program to implement Binary Search Tree(BST) .

## Program

```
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

## Sample Output

<img width="726" height="78" alt="image" src="https://github.com/user-attachments/assets/ce9fbbc2-053a-47e7-91a1-c57410de5854" />



[Back to Index](#index)

---

<div style="page-break-after: always;"></div>


# Program 18: Floyd-Warshall Algorithm

## Aim

To write a Python program to implement Floyd-Warshall Algorithm using distance matrix .

## Program

```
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

## Sample Output

<img width="726" height="202" alt="image" src="https://github.com/user-attachments/assets/f054d127-0446-4d51-91b8-edec2a342b0e" />

[Back to Index](#index)

---

<div style="page-break-after: always;"></div>


# Program 19: Fibonacci Series using Dynamic Programming (DP)

## Aim

To write a Python program to show Fibonacci Series using Dynamic Programming (DP).

## Program

```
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

## Sample Output

<img width="726" height="65" alt="image" src="https://github.com/user-attachments/assets/dc3bb529-c224-4417-910b-1e54e6e4963a" />



[Back to Index](#index)

---

<div style="page-break-after: always;"></div>


# Program 20: Fibonacci Series using Recursion

## Aim

To write a Python program to show Fibonacci Series using Recursion.

## Program

```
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

## Sample Output

<img width="727" height="42" alt="image" src="https://github.com/user-attachments/assets/6c29d962-bfe2-4e24-9d33-27d5b446e522" />



[Back to Index](#index)

---

<div style="page-break-after: always;"></div>
