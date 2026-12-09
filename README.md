# 📊 Comparison of Sorting Algorithms

An experimental comparison of four classic sorting algorithms in **C++**: **Bubble Sort, Selection Sort, Merge Sort and Quick Sort**. Each one is timed on sorted and reverse-sorted inputs of different sizes.

> Analysis of Algorithms (AOA) course assignment. The full write-up is in [`docs/Sorting-Algorithms-Report.pdf`](docs/Sorting-Algorithms-Report.pdf).

---

## 🧪 Experiment Design

Each algorithm is tested on **4 input cases**, which gives **16 runs** in total:

| Case | Size | Input order | Example |
|------|------|-------------|---------|
| 1 | 5 | Sorted | `[1, 2, 3, 4, 5]` |
| 2 | 5 | Reverse sorted | `[5, 4, 3, 2, 1]` |
| 3 | 100 | Sorted | `[1, 2, ..., 100]` |
| 4 | 100 | Reverse sorted | `[100, 99, ..., 1]` |

Execution time is measured with `clock()` from `<ctime>` and printed in nanoseconds.

## ⏱️ Theoretical Complexity

| Algorithm | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |

## 📁 Project Structure

```
COMPARISON-OF-SORTING-ALGORITHMS/
├── src/
│   ├── bubble-sort/      # 5-sorted, 5-reverse, 100-sorted, 100-reverse
│   ├── selection-sort/
│   ├── merge-sort/
│   └── quick-sort/
└── docs/
    └── Sorting-Algorithms-Report.pdf
```

## 🚀 How to Run

You need a C++ compiler (g++, or any IDE such as VS Code, Dev-C++ or Code::Blocks).

```bash
git clone https://github.com/AHMEDALI-G/COMPARISON-OF-SORTING-ALGORITHMS.git
cd COMPARISON-OF-SORTING-ALGORITHMS

# example: Merge Sort on 100 reverse-sorted elements
g++ src/merge-sort/100-reverse.cpp -o merge_sort
./merge_sort
```

Each program prints the sorted array and the time it took.

## 🛠️ Tech Stack

![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)

## 👨‍💻 Author

**Ahmed Ali** · BS Computer Science, Riphah International University
GitHub: [@AHMEDALI-G](https://github.com/AHMEDALI-G)
