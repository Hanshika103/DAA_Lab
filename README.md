<div align="center">

MODY UNIVERSITY OF SCIENCE AND TECHNOLOGY
School of Engineering and Technology

<img width="154" height="157" alt="Mody_University_logo" src="https://github.com/user-attachments/assets/11e32514-7869-4f2d-afc9-b45171b58488" />




DESIGN AND ANALYSIS OF ALGORITHMS LAB
LAB RECORD



Student Name: Hanshika Mukati

Enrollment Number: 240041

Faculty Name: Dr. Prevesh Kumar Bishnoi



Mody University of Science and Technology

School of Engineering and Technology

Lakshmangarh, Rajasthan
</div>

<div style="page-break-after: always;"></div>

<a id="index"></a>
INDEX
<table style="width:100%; border-collapse:collapse;">
  <tr><th style="width:10%;">S. No.</th><th style="width:65%;">Program</th><th style="width:25%;">Link</th></tr>
  <tr><td>1</td><td>Linear Search</td><td><a href="#program-1-linear-search">Program 1</a></td></tr>
  <tr><td>2</td><td>Binary Search</td><td><a href="#program-2-binary-search">Program 2</a></td></tr>
  <tr><td>3</td><td>Selection Sort</td><td><a href="#program-3-selection-sort">Program 3</a></td></tr>
  <tr><td>4</td><td>Insertion Sort</td><td><a href="#program-4-insertion-sort">Program 4</a></td></tr>
  <tr><td>5</td><td>Bubble Sort</td><td><a href="#program-5-bubble-sort">Program 5</a></td></tr>
  <tr><td>6</td><td>Merge Sort</td><td><a href="#program-6-merge-sort">Program 6</a></td></tr>
  <tr><td>7</td><td>Quick Sort</td><td><a href="#program-7-quick-sort">Program 7</a></td></tr>
  <tr><td>8</td><td>Directed Graph (DG)</td><td><a href="#program-8-directed-graph-dg">Program 8</a></td></tr>
  <tr><td>9</td><td>Undirected Graph (UG)</td><td><a href="#program-9-undirected-graph-ug">Program 9</a></td></tr>
  <tr><td>10</td><td>Directed Weighted Graph (DWG)</td><td><a href="#program-10-directed-weighted-graph-dwg">Program 10</a></td></tr>
  <tr><td>11</td><td>Undirected Weighted Graph (UWG)</td><td><a href="#program-11-undirected-weighted-graph-uwg">Program 11</a></td></tr>
  <tr><td>12</td><td>BFS and DFS</td><td><a href="#program-12-bfs-and-dfs">Program 12</a></td></tr>
  <tr><td>13</td><td>Dijkstra Algorithm</td><td><a href="#program-13-dijkstra-algorithm">Program 13</a></td></tr>
  <tr><td>14</td><td>Bellman-Ford Algorithm</td><td><a href="#program-14-bellman-ford-algorithm">Program 14</a></td></tr>
  <tr><td>15</td><td>Prim's Algorithm</td><td><a href="#program-15-prims-algorithm">Program 15</a></td></tr>
  <tr><td>16</td><td>Kruskal's Algorithm</td><td><a href="#program-16-kruskals-algorithm">Program 16</a></td></tr>
  <tr><td>17</td><td>Plot Complexity Curves</td><td><a href="#program-17-plot-complexity-curves">Program 17</a></td></tr>
  <tr><td>18</td><td>Measure Execution Time</td><td><a href="#program-18-measure-execution-time">Program 18</a></td></tr>
  <tr><td>19</td><td>Measure Memory Usage</td><td><a href="#program-19-measure-memory-usage">Program 19</a></td></tr>
  <tr><td>20</td><td>Class Method and Static Method</td><td><a href="#program-20-class-method-and-static-method">Program 20</a></td></tr>
  <tr><td>21</td><td>Delete an Object</td><td><a href="#program-21-delete-an-object">Program 21</a></td></tr>
</table>

<div style="page-break-after: always;"></div>

<a id="program-1-linear-search"></a>
Program 1: Linear Search
Aim
To write a Python program to search for an element in a list using Linear Search.
Program
def linear_search(arr, target):
    for index, value in enumerate(arr):
        if value == target:
            return index
    return -1

if __name__ == "__main__":
    data = [12, 7, 25, 3, 18]
    target = 3
    result = linear_search(data, target)
    print("Element found at index:", result if result != -1 else "Not found")
Sample Output
Element found at index: 3
Complexity
- Best time: O(1)
- Average/Worst time: O(n)
- Auxiliary space: O(1)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-2-binary-search"></a>
Program 2: Binary Search
Aim
To write a Python program to search for an element in a sorted list using Binary Search.
Program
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
    target = 18
    result = binary_search(data, target)
    print("Element found at index:", result if result != -1 else "Not found")
Sample Output
Element found at index: 3
Complexity
- Best time: O(1)
- Average/Worst time: O(log n)
- Auxiliary space: O(1)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-3-selection-sort"></a>
Program 3: Selection Sort
Aim
To sort a list of elements in ascending order using Selection Sort.
Program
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
    print("Sorted list:", selection_sort(data))
Sample Output
Sorted list: [11, 12, 22, 25, 64]
Complexity
- Best/Average/Worst time: O(n²)
- Auxiliary space: O(1)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-4-insertion-sort"></a>
Program 4: Insertion Sort
Aim
To sort a list of elements in ascending order using Insertion Sort.
Program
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
    print("Sorted list:", insertion_sort(data))
Sample Output
Sorted list: [1, 2, 3, 4, 5, 6]
Complexity
- Best time: O(n)
- Average/Worst time: O(n²)
- Auxiliary space: O(1)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-5-bubble-sort"></a>
Program 5: Bubble Sort
Aim
To sort a list in ascending order by repeatedly comparing and swapping adjacent elements.
Program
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
    print("Sorted list:", bubble_sort(data))
Sample Output
Sorted list: [1, 2, 4, 5, 8]
Complexity
- Best time: O(n) with early stopping
- Average/Worst time: O(n²)
- Auxiliary space: O(1)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-6-merge-sort"></a>
Program 6: Merge Sort
Aim
To sort a list using the divide-and-conquer Merge Sort algorithm.
Program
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
    print("Sorted list:", merge_sort(data))
Sample Output
Sorted list: [3, 9, 10, 27, 38, 43, 82]
Complexity
- Best/Average/Worst time: O(n log n)
- Auxiliary space: O(n)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-7-quick-sort"></a>
Program 7: Quick Sort
Aim
To sort a list using the Quick Sort divide-and-conquer algorithm.
Program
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
    print("Sorted list:", quick_sort(data))
Sample Output
Sorted list: [1, 5, 7, 8, 9, 10]
Complexity
- Best/Average time: O(n log n)
- Worst time: O(n²)
- Auxiliary space: average O(log n), worst O(n) recursion stack
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-8-directed-graph-dg"></a>
Program 8: Directed Graph (DG)
Aim
To represent a directed graph using an adjacency list.
Program
def build_directed_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}
    for u, v in edges:
        graph[u].append(v)
    return graph

if __name__ == "__main__":
    vertices = [0, 1, 2, 3]
    edges = [(0, 1), (0, 2), (2, 3)]
    print("Adjacency list:", build_directed_graph(vertices, edges))
Sample Output
Adjacency list: {0: [1, 2], 1: [], 2: [3], 3: []}
Complexity
- Build time: O(V + E)
- Space: O(V + E)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-9-undirected-graph-ug"></a>
Program 9: Undirected Graph (UG)
Aim
To represent an undirected graph using an adjacency list.
Program
def build_undirected_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    return graph

if __name__ == "__main__":
    vertices = [0, 1, 2, 3]
    edges = [(0, 1), (0, 2), (2, 3)]
    print("Adjacency list:", build_undirected_graph(vertices, edges))
Sample Output
Adjacency list: {0: [1, 2], 1: [0], 2: [0, 3], 3: [2]}
Complexity
- Build time: O(V + E)
- Space: O(V + E)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-10-directed-weighted-graph-dwg"></a>
Program 10: Directed Weighted Graph (DWG)
Aim
To represent a directed weighted graph using an adjacency list.
Program
def build_directed_weighted_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}
    for u, v, weight in edges:
        graph[u].append((v, weight))
    return graph

if __name__ == "__main__":
    vertices = ["A", "B", "C", "D"]
    edges = [("A", "B", 5), ("A", "C", 2), ("C", "D", 7)]
    print("Adjacency list:", build_directed_weighted_graph(vertices, edges))
Sample Output
Adjacency list: {'A': [('B', 5), ('C', 2)], 'B': [], 'C': [('D', 7)], 'D': []}
Complexity
- Build time: O(V + E)
- Space: O(V + E)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-11-undirected-weighted-graph-uwg"></a>
Program 11: Undirected Weighted Graph (UWG)
Aim
To represent an undirected weighted graph using an adjacency list.
Program
def build_undirected_weighted_graph(vertices, edges):
    graph = {vertex: [] for vertex in vertices}
    for u, v, weight in edges:
        graph[u].append((v, weight))
        graph[v].append((u, weight))
    return graph

if __name__ == "__main__":
    vertices = ["A", "B", "C", "D"]
    edges = [("A", "B", 5), ("A", "C", 2), ("C", "D", 7)]
    print("Adjacency list:", build_undirected_weighted_graph(vertices, edges))
Sample Output
Adjacency list: {'A': [('B', 5), ('C', 2)], 'B': [('A', 5)], 'C': [('A', 2), ('D', 7)], 'D': [('C', 7)]}
Complexity
- Build time: O(V + E)
- Space: O(V + E)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-12-bfs-and-dfs"></a>
Program 12: Breadth-First Search (BFS) and Depth-First Search (DFS)
Aim
To traverse an undirected graph using BFS and DFS.
Program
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
        order = []
        while queue:
            node = queue.popleft()
            order.append(node.data)
            for neighbor in node.neighbors:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
        print(*order)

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
print("DFS:")
graph.DFS(A)
print()
Sample Output
BFS:
A B C D E
DFS:
A B D C E
Complexity
- Time: O(V + E) for both traversals
- Auxiliary space: O(V)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-13-dijkstra-algorithm"></a>
Program 13: Dijkstra Algorithm
Aim
To find the shortest distances from a source vertex in a graph with non-negative edge weights.
Program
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
Sample Output
A 0
B 3
C 1
D 4
Complexity
- Time: O(V² + E) for this implementation
- Auxiliary space: O(V)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-14-bellman-ford-algorithm"></a>
Program 14: Bellman-Ford Algorithm
Aim
To find shortest distances when edges may have negative weights and detect reachable negative-weight cycles.
Program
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
Sample Output
A 0
B 4
C 2
D 5
Complexity
- Time: O(VE)
- Auxiliary space: O(V)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-15-prims-algorithm"></a>
Program 15: Prim's Algorithm
Aim
To find a Minimum Spanning Tree (MST) of a connected, undirected, weighted graph using Prim's algorithm.
Program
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
Sample Output
A -- 2 -- B
B -- 1 -- C
B -- 4 -- D
D -- 2 -- E
Total Cost = 9
Complexity
- Time: O(V² + E) for this implementation
- Auxiliary space: O(V)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-16-kruskals-algorithm"></a>
Program 16: Kruskal's Algorithm
Aim
To find a Minimum Spanning Tree by selecting edges in increasing order of weight while avoiding cycles.
Program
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
            root_a, root_b = find(a), find(b)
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
Sample Output
B -- 1 -- C
A -- 2 -- B
D -- 2 -- E
B -- 4 -- D
Total Cost = 9
Complexity
- Time: O(E log E)
- Space: O(V + E)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-17-plot-complexity-curves"></a>
Program 17: Plot Complexity Curves
Aim
To plot and compare the growth rates of log(n), n, n log(n), and n² using Matplotlib.
Program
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
Sample Output
A line graph displaying the four growth curves: log(n), n, n log(n), and n².
Complexity
- Time: O(n) to generate the value lists
- Space: O(n)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-18-measure-execution-time"></a>
Program 18: Measure Execution Time
Aim
To measure the time taken by a Python code block using time.perf_counter().
Program
import time

start = time.perf_counter()
for i in range(1_000_000):
    pass
end = time.perf_counter()

print("Execution Time:", end - start, "seconds")
Sample Output
Execution Time: (varies by computer) seconds
Complexity
- Time: O(n) for the loop
- Space: O(1)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-19-measure-memory-usage"></a>
Program 19: Measure Memory Usage
Aim
To measure current and peak traced Python memory allocations using tracemalloc.
Program
import tracemalloc

tracemalloc.start()
a = [i for i in range(100_000)]
current, peak = tracemalloc.get_traced_memory()
print("Current Memory:", current, "bytes")
print("Peak Memory:", peak, "bytes")
tracemalloc.stop()
Sample Output
Current Memory: (varies by Python version and system) bytes
Peak Memory: (varies by Python version and system) bytes
Complexity
- Time: O(n) to create the list
- Space: O(n) for the list
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-20-class-method-and-static-method"></a>
Program 20: Class Method and Static Method
Aim
To demonstrate class attributes, instance attributes, class methods, and static methods in Python.
Program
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
Sample Output
out 20
static 10
class 20
static 10
out 90
instance 40
Complexity
- Time: O(1) for these operations
- Space: O(1)
Back to Index
<div style="page-break-after: always;"></div>

<a id="program-21-delete-an-object"></a>
Program 21: Delete an Object
Aim
To demonstrate deleting an object attribute and deleting the variable that refers to an object.
Program
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def myfunc(self):
        print("Hello my name is " + self.name)

p1 = Person("John", 36)
p1.myfunc()

del p1.age
# print(p1.age)  # Raises AttributeError because age was deleted

del p1
# print(p1)  # Raises NameError because p1 no longer exists
Sample Output
Hello my name is John
Complexity
- Time: O(1) for these simple operations
- Space: del removes a reference or attribute; the object is freed when no references remain.
Back to Index
