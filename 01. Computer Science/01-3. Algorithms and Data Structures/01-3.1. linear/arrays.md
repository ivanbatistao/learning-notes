**Resources**:
* [Technical Interview Handbook - Arrays](https://www.techinterviewhandbook.org/algorithms/array/)
* [Coding university - Arrays](https://github.com/jwasham/coding-interview-university#arrays)
* [Data Structures & Algorithms by Adrian Mejia - Arrays](https://books.adrianmejia.com/dsajs-data-structures-algorithms-javascript/)
* [Data Structures and Algorithms with JavaScript](https://www.oreilly.com/library/view/data-structures-and/9781449373931/)
* [Data Structures and Algorithms - CS Dojo, Arrays](https://www.youtube.com/watch?v=pmN9ExDf3yQ&list=PLBZBJbE_rGRV8D7XZ08LK6z-4zPoWzu5H&index=2&pp=iAQB)

---

## What's an array?
* Arrays hold values (usually of the same type - depending on the programming language) at contiguous memory location
* We're usually concerned about index / position and the element itself
* The way arrays are implemented in the programming language can affect time complexity of operations

### Advantages of arrays
*  Store multiple elements with the same variable name
* Accessing elements is fast using indexes as opposed to linked lists

### Disadvantages
* Addition and removal in the middle can be slow since the remaining elements should be shifted to accommodate
* For certain languages where size is fixed (not dynamic) insertion at the end can cause to create a new array

### Common terms
* **Subarray:** a range of contiguous values within an array. 
	 **Example:** given an array `[2, 3, 6, 1, 5, 4]`, **`[3, 6, 1]` is a subarray** while `[3, 1, 5]` is not a subarray.
* **Subsequence:** a sequence that can be derived from the array by deleting some or no elements without changing the order of the elements
	* **Example:** given an array `[2, 3, 6, 1, 5, 4]`, **`[3, 1, 5]` is a subsequence** but `[3, 5, 1]` is not a subsequence.


### Patterns for solving interview questions
* [[two-pointers|Two pointers]]
* Sliding window