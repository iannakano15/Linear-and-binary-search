# Linear and Binary Search

## Name : Ian Nakano

## Course: CISC 187

## Date: 02/15/26

---

# Question 1 - How many steps would it take to perform a linear search for the number 8 in the ordered array, [2, 4, 6, 8, 10, 12, 13]?

## It would take 4 steps to reach number 8.

# Question 2 - How many steps would binary search take for the previous example?

## It would take 1 step using binary search.

# Question 3 - What is the maximum number of steps it would take to perform a binary search on an array of size 100,000?

## It would take a maximum of about 17 steps.

### log2(100,000) = 16.609

## Question 4 - Write a C++ program that implements both linear search and binary search algorithms using an array of 100,000 elements. The program should record and report the number of steps (comparisons) performed during each search operation. In addition, analyze and justify the observed behavior by providing a theoretical explanation using Big-O notation, demonstrating why linear search exhibits O(N) complexity and binary search exhibits O(logN)complexity.

---

```cpp
#include <iostream>
using namespace std;

const int SIZE = 100000;

int linearSearch(int arr[], int key, int &steps) {
    steps = 0;
    for(int i = 0; i < SIZE; i++) {
        steps++;
        if(arr[i] == key)
            return i;
    }
    return -1;
}

int binarySearch(int arr[], int key, int &steps) {
    steps = 0;
    int left = 0, right = SIZE - 1;
    
    while(left <= right) {
        steps++;
        int mid = left + (right - left) / 2;
        
        if(arr[mid] == key)
            return mid;
        else if(arr[mid] < key)
            left = mid + 1;
        else
            right = mid - 1;
    }
    return -1;
}

int main() {
    static int arr[SIZE];
    
    for(int i = 0; i < SIZE; i++)
        arr[i] = i + 1;  // Sorted array

    int key = 99999;
    int stepsLinear, stepsBinary;

    linearSearch(arr, key, stepsLinear);
    binarySearch(arr, key, stepsBinary);

    cout << "Linear Search Steps: " << stepsLinear << endl;
    cout << "Binary Search Steps: " << stepsBinary << endl;

    return 0;
}

```
## Question 5 - Write pseudocode for a randomized search algorithm that searches for a given key by randomly selecting indices without repetition. Use a dataset of 100,000 distinct elements, stored in a vector. Each element may be examined at most once during the search. Analyze and state the best-case, average-case, and worst-case time complexities of this algorithm using Big-O notation.
## Then, implement the algorithm in C++, using only the following standard headers: <vector> for data storage, <random> for random index generation, and <iostream> for input and output. The implementation should track and report the number of comparisons performed during the search.
## Finally, compare and contrast the randomized search algorithm with linear search and binary search in terms of time complexity, data requirements (such as ordering), and practical efficiency. Discuss scenarios in which each approach may be preferred, highlighting the advantages and limitations of randomized search relative to linear and binary search.

---
 // Pseudocode 
// write code for a randomized search algorithm
/* 
1. Create a boolean array and set all values to false.
2. Set steps to 0
3. While there are still unvisited elements:
   a. Generate a random index i between 0 and N-1.
   b. If visited[i] is false:
   - Mark visited[i] = true
   - increment steps
   - If V[i] == key, return i (key found).
4. If all elements are visited and key is not found, return -1.
   

# Time Complexity
## Best Case: O(1)
## Average Case: O(N)
## Worst Case : O(N)

---

```cpp
#include <vector>
#include <random>
#include <iostream>

using namespace std;

int randomizedSearch(vector<int>& V, int key, int &steps) {
    int n = V.size();
    vector<bool> visited(n, false);
    steps = 0;

    random_device rd;
    mt19937 gen(rd());
    uniform_int_distribution<> dist(0, n - 1);

    int visitedCount = 0;

    while(visitedCount < n) {
        int i = dist(gen);

        if(!visited[i]) {
            visited[i] = true;
            visitedCount++;
            steps++;

            if(V[i] == key)
                return i;
        }
    }

    return -1;
}

int main() {
    const int SIZE = 100000;
    vector<int> data(SIZE);

    for(int i = 0; i < SIZE; i++)
        data[i] = i + 1;

    int key = 99999;
    int steps;

    randomizedSearch(data, key, steps);

    cout << "Randomized Search Steps: " << steps << endl;

    return 0;
}

```
## Linear Search, Binary Search, Randomized Search Algorithm Comparison
### Linear Search, Time Complexity O(N), Does Not Require Sorted Data, Worst Case N
### Binary Search, Time Complexity O(log N), Requires Sorted Data, Worst Case log N
### Randomized Search, Time Complexity O(N), Does Not Require Sorted Data, Worst Case N
---
- Linear search is simple and work on any dataset but scales poorly.
- Binary search is extremely efficent for large sorted datasets.
- Randomized search does not improve asymptotic performance over linear search but may be useful in probolistic contexts
## Binary Searach is significantly more efficent for large sorted datasets, requiring at more about 17 comparisons for 100,000 elements, commpared to up to 100,000 comparisons for linear or randomized search. 
