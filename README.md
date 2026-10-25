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

**Question:** Represent a directed, unweighted graph using an adjacency list.

```python
def directed_graph(vertices, edges):
    graph = {v: [] for v in vertices}

    for u, v in edges:
        graph[u].append(v)

    return graph

vertices = [0, 1, 2, 3]
edges = [(0, 1), (0, 2), (2, 3)]

print(directed_graph(vertices, edges))
```

- **Time:** `O(V + E)`
- **Space:** `O(V + E)`

---

## 9. Undirected Graph (UG)

**Question:** Represent an undirected, unweighted graph using an adjacency list.

```python
def undirected_graph(vertices, edges):
    graph = {v: [] for v in vertices}

    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    return graph

vertices = [0, 1, 2, 3]
edges = [(0, 1), (0, 2), (2, 3)]

print(undirected_graph(vertices, edges))
```

- **Time:** `O(V + E)`
- **Space:** `O(V + E)`

---

## 10. Directed Weighted Graph (DWG)

**Question:** Represent a directed, weighted graph using an adjacency list.

```python
def directed_weighted_graph(vertices, edges):
    graph = {v: [] for v in vertices}

    for u, v, weight in edges:
        graph[u].append((v, weight))

    return graph

vertices = [0, 1, 2, 3]
edges = [(0, 1, 5), (0, 2, 3), (2, 3, 7)]

print(directed_weighted_graph(vertices, edges))
```

- **Time:** `O(V + E)`
- **Space:** `O(V + E)`

---

## 11. Undirected Weighted Graph (UWG)

**Question:** Represent an undirected, weighted graph using an adjacency list.

```python
def undirected_weighted_graph(vertices, edges):
    graph = {v: [] for v in vertices}

    for u, v, weight in edges:
        graph[u].append((v, weight))
        graph[v].append((u, weight))

    return graph

vertices = [0, 1, 2, 3]
edges = [(0, 1, 5), (0, 2, 3), (2, 3, 7)]

print(undirected_weighted_graph(vertices, edges))
```

- **Time:** `O(V + E)`
- **Space:** `O(V + E)`
