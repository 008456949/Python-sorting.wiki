# Python Sorting Algorithms

This repository contains implementations of various sorting algorithms in Python. Sorting algorithms are fundamental to computer science and are used to arrange the elements of a list in a particular order (ascending or descending).

## Table of Contents

- [Sorting Algorithms](#sorting-algorithms)
  - [Bubble Sort](#bubble-sort)
  - [Selection Sort](#selection-sort)
  - [Insertion Sort](#insertion-sort)
  - [Merge Sort](#merge-sort)
  - [Quick Sort](#quick-sort)
  - [Heap Sort](#heap-sort)
  - [Radix Sort](#radix-sort)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Sorting Algorithms

### Bubble Sort

Bubble Sort is a simple comparison-based algorithm where each pair of adjacent elements is compared and the elements are swapped if they are in the wrong order. This process repeats until the list is sorted.

### Selection Sort

Selection Sort divides the input list into two parts: a sorted sublist of items which is built up from left to right at the front (left) of the list and a sublist of the remaining unsorted items. The algorithm proceeds by finding the smallest element in the unsorted sublist, exchanging it with the leftmost unsorted element, and moving the sublist boundaries one element to the right.

### Insertion Sort

Insertion Sort builds the final sorted list one item at a time. It is much less efficient on large lists than more advanced algorithms such as quicksort, heapsort, or merge sort. However, insertion sort provides several advantages:
- Simple implementation
- Efficient for (quite) small data sets
- More efficient in practice than most other simple quadratic (i.e., O(n^2)) algorithms such as selection sort or bubble sort
- Adaptive, i.e., efficient for data sets that are already substantially sorted

### Merge Sort

Merge Sort is an efficient, stable, and comparison-based sorting algorithm. Most implementations produce a stable sort, meaning that the implementation preserves the input order of equal elements in the sorted output. Merge Sort is a divide and conquer algorithm that was invented by John von Neumann in 1945.

### Quick Sort

Quick Sort is an efficient, in-place, comparison-based sorting algorithm. It is a divide-and-conquer algorithm that works by selecting a 'pivot' element from the array and partitioning the other elements into two sub-arrays, according to whether they are less than or greater than the pivot.

### Heap Sort

Heap Sort is a comparison-based sorting technique based on a binary heap data structure. It is similar to selection sort where we first find the maximum element and place the maximum element at the end. We repeat the same process for the remaining elements.

### Radix Sort

Radix Sort is a non-comparative sorting algorithm. It avoids comparison by creating and distributing elements into buckets according to their radix. For elements with more than one significant digit, this bucketing process is repeated for each digit.

## Installation

Clone the repository:

```sh
git clone https://github.com/008456949/Python.git
```

## Usage

You can test each sorting algorithm by running the corresponding Python script. For example, to test the Bubble Sort algorithm:

```sh
python bubble_sort.py
```

Each script contains a sample list and will output the sorted list to the console.

## Contributing

Contributions are welcome! Please submit a pull request or open an issue to discuss your ideas for improving the repository.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
