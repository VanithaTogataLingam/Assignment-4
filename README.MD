# Assignment 4: Heap Data Structures - Implementation, Analysis, and Applications


## Overview

This project provides a comprehensive implementation of heap data structures in Python, including:
- Heapsort algorithm with theoretical and empirical analysis
- Binary heap-based Priority Queue with all core operations
- Task scheduling simulation demonstrating real-world applications
- Performance comparison with Quicksort and Mergesort

## Project Structure

```
├── main.ipynb    # Main implementation jupyter notebook
├── README.md                   # This file
└── Assignment4_Report.docx     # Detailed analysis report
```

## Features

### 1. Heapsort Implementation
- **Algorithm**: Max-heap based sorting
- **Time Complexity**: O(n log n) in all cases (worst, average, best)
- **Space Complexity**: O(1) - in-place sorting
- **Key Components**:
  - `heapify()` - Maintains heap property
  - `sort()` - Complete sorting implementation

### 2. Priority Queue
- **Data Structure**: Array-based binary max-heap
- **Operations** (all O(log n) except where noted):
  - `insert(task)` - Add new task
  - `extract_max()` - Remove and return highest priority task
  - `increase_key(task_id, new_priority)` - Increase task priority
  - `decrease_key(task_id, new_priority)` - Decrease task priority
  - `is_empty()` - Check if empty (O(1))
  - `peek()` - View highest priority task (O(1))

### 3. Task Scheduling Simulator
- Priority-based task scheduling
- Dynamic priority updates
- Real-time processing simulation
- Completion tracking

### 4. Performance Analysis
- Empirical comparison with Quicksort and Mergesort
- Multiple input distributions tested:
  - Random
  - Sorted
  - Reverse-sorted
  - Nearly sorted
- Various input sizes: 100, 500, 1000, 2000, 5000, 10000 elements

## Installation & Requirements

### Prerequisites
- Python 3.7 or higher
- No external dependencies required (uses only Python standard library)


### Running the Complete Demo
Using a Jupyter sever or a virtual env with the Jupyter Notebook extension in Visual studio code, run all the cells in main.ipynb

This will execute:
1. Heapsort demonstrations on various test cases
2. Priority Queue operation demonstrations
3. Task scheduling simulation
4. Empirical performance comparison of sorting algorithms

### Using Individual Components

#### Heapsort
```python
from heap_assignment import HeapSort

# Sort an array
arr = [64, 34, 25, 12, 22, 11, 90]
sorted_arr = HeapSort.sort(arr)
print(sorted_arr)  # [11, 12, 22, 25, 34, 64, 90]
```

#### Priority Queue
```python
from heap_assignment import PriorityQueue, Task

# Create priority queue
pq = PriorityQueue()

# Add tasks
task1 = Task(task_id=1, priority=5, arrival_time=0.0, description="Critical bug")
task2 = Task(task_id=2, priority=3, arrival_time=0.5, description="Feature request")

pq.insert(task1)
pq.insert(task2)

# Get highest priority task
urgent_task = pq.extract_max()
print(urgent_task)  # Task(1, priority=5)

# Update priority
pq.increase_key(task_id=2, new_priority=8)
```

#### Task Scheduler
```python
from heap_assignment import TaskScheduler, Task

scheduler = TaskScheduler()

# Add tasks
tasks = [
    Task(1, 5, 0.0, 10.0, "Database backup"),
    Task(2, 3, 0.5, 15.0, "Generate reports"),
    Task(3, 7, 1.0, 8.0, "Handle API request")
]

for task in tasks:
    scheduler.add_task(task)

# Run simulation
scheduler.run_simulation(num_cycles=3)
```

#### Performance Benchmarking
```python
from heap_assignment import benchmark_sorting_algorithms

# Compare algorithms on different input sizes
benchmark_sorting_algorithms(sizes=[100, 500, 1000, 5000])
```

## Key Findings

### Time Complexity Analysis

| Operation | Complexity | Explanation |
|-----------|-----------|-------------|
| Heapsort | O(n log n) | Building heap: O(n), n extractions: O(n log n) |
| PQ Insert | O(log n) | Heapify up through tree height |
| PQ Extract Max | O(log n) | Heapify down through tree height |
| PQ Increase Key | O(log n) | Update + heapify up |
| PQ Decrease Key | O(log n) | Update + heapify down |
| PQ Is Empty | O(1) | Simple length check |

### Empirical Performance Summary

**Random Distribution** (1000 elements):
- Heapsort: ~2-3ms
- Quicksort: ~1-2ms (faster average case)
- Mergesort: ~2-3ms

**Sorted Distribution** (1000 elements):
- Heapsort: ~2-3ms (consistent)
- Quicksort: ~0.5-1ms (best case)
- Mergesort: ~2-3ms (consistent)

**Reverse-Sorted Distribution** (1000 elements):
- Heapsort: ~2-3ms (consistent)
- Quicksort: ~1-2ms
- Mergesort: ~2-3ms (consistent)

**Key Observations:**
- Heapsort maintains O(n log n) across all distributions
- Quicksort shows variable performance based on input
- Mergesort is consistent but requires O(n) extra space
- Heapsort is ideal when predictable performance and O(1) space are required

## Design Decisions

### 1. Array-Based Heap Representation
**Choice**: Python list (dynamic array)

**Justification**:
- O(1) random access for parent/child index calculations
- Simple navigation: parent(i) = (i-1)//2, left(i) = 2i+1, right(i) = 2i+2
- Efficient memory usage with automatic resizing
- Cache-friendly due to contiguous memory

### 2. Max-Heap for Priority Queue
**Choice**: Max-heap (highest priority first)

**Justification**:
- Natural for scheduling where urgent tasks (high priority) process first
- Consistent with common scheduling paradigms
- Easy to convert to min-heap by negating priorities if needed

### 3. Task Map for O(log n) Updates
**Enhancement**: Dictionary mapping task_id to heap index

**Benefit**:
- Enables O(1) task lookup
- Makes increase_key() and decrease_key() O(log n) instead of O(n)
- Critical for real-world applications requiring priority updates

## Testing

The implementation includes comprehensive testing through:
1. **Unit Tests**: Individual operation verification
2. **Integration Tests**: Complete workflow demonstrations
3. **Performance Tests**: Empirical timing comparisons
4. **Edge Cases**: Empty queues, single elements, duplicate priorities

## Performance Optimization

- In-place heapsort (O(1) space)
- Iterative heapify where possible
- Task map for efficient priority updates
- Minimal object creation overhead

## Limitations & Future Enhancements

### Current Limitations
- No persistence (in-memory only)
- Single-threaded execution
- No task cancellation mechanism

### Potential Enhancements
- Thread-safe priority queue with locks
- Persistent storage integration
- Task cancellation and modification
- Multiple priority levels (multi-level queue)
- Deadline-aware scheduling (EDF algorithm)
- Visual heap structure display

## References

1. Cormen, T. H., et al. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
2. Sedgewick, R., & Wayne, K. (2011). *Algorithms* (4th ed.). Addison-Wesley.
3. Python Documentation: https://docs.python.org/3/

