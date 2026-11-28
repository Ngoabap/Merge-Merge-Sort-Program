# 🔀 Merge / Merge Sort Program

A clean and efficient implementation of the **Merge Sort** algorithm, demonstrating the **Divide and Conquer** paradigm. This program recursively splits an unsorted dataset into smaller sub-arrays, sorts them, and merges them back together in guaranteed O(n \log n) time complexity.

---

## 🎯 Project Objectives
* Understand and implement recursive **Divide and Conquer** algorithms.
* Implement the core `merge()` and `mergeSort()` functions from scratch.
* Guarantee predict-table O(n \log n) performance regardless of the initial data order (best, average, and worst cases).
* Analyze memory allocation and auxiliary space requirements during the merging phase.

---

## 🧠 How It Works

Merge Sort operates in two main phases:
1. **Divide:** Recursively split the array in half until each sub-array contains only one element (which is inherently sorted).
2. **Conquer (Merge):** Repeatedly merge pairs of sorted sub-arrays to produce new sorted sub-arrays until a single sorted array remains.

```text
Unsorted Array: [38, 27, 43, 3, 9, 82, 10]
                   /                  \
          [38, 27, 43, 3]         [9, 82, 10]
             /       \              /      \
        [38, 27]   [43, 3]      [9, 82]    [10]
         /    \     /    \       /    \      |
       [38]  [27] [43]   [3]   [9]   [82]  [10]
         \    /     \    /       \    /      |
        [27, 38]   [3, 43]      [9, 82]    [10]
             \       /              \      /
          [3, 27, 38, 43]         [9, 10, 82]
                   \                  /
Sorted Array:   [3, 9, 10, 27, 38, 43, 82]
```

---

## 📊 Complexity Analysis

|         Metric        |    Complexity   |                       Explanation                       |
|-----------------------|-----------------|---------------------------------------------------------|
| **Best Case Time**    |   O(n \log n)   | Always divides the array in half and merges linearly.   |
| **Average Case Time** |   O(n \log n)   | Consistent performance on random datasets.              |
| **Worst Case Time**   |   O(n \log n)   | Unlike Quick Sort, performance never degrades to O(n²). |
| **Space Complexity**  |       O(n)      | Requires temporary auxiliary arrays for merging.        |


---

## 🚀 Getting Started

### Prerequisites
* A C compiler such as **GCC** 

### Compilation & Execution
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Ngoabap/Merge-Merge-Sort-Program.git
   cd merge_sort.c
   ```

2. **Compile the code:**
   ```bash
   gcc merge_sort.c -o merge_sort -Wall -O2
   ```

3. **Run the program:**
   ```bash
   ./merge_sort
   ```

---

## 💻 Example Output

```text
Original array:
38 27 43 3 9 82 10

Sorted array:
3 9 10 27 38 43 82
```

---

## 👤 Author
* **Ngoabap Rayan** – Computer Science Student
* GitHub: https://github.com/Ngoabap
