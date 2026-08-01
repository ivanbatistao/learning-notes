
Two Pointers is a pattern where two pointers iterate through the data structure in tandem until one or both of the pointers hit a certain condition. Two Pointers is often useful when searching pairs in a sorted array or linked list; for example, when you have to compare each element of an array to its other elements.

* **Converging pointers:** pointers start at opposite ends of the data structure and then move inward towards each other. The pointers adjust their positions based on comparison until certain condition is met or they cross each other
	![[Pasted image 20260715082550.png]]
	![[Pasted image 20260715082606.png]]
* **Parallel pointers**: pointers starts at the same end, usually the beginning and move in the same direction. The right pointer is used to find information and the left pointer is used to track progress or maintain constraints. **_Sliding window_** _is a popular variation of this approach_
	![[Pasted image 20260715082641.png]]
	![[Pasted image 20260715082654.png]]
* **Trigger based pointers:** the first pointers move independently until it finds an element that meets certain condition. Once that condition is met, the second pointer starts moving in order to find additional information related to the first one
	![[Pasted image 20260715082824.png]]
	![[Pasted image 20260715082909.png]]
	![[Pasted image 20260715082938.png]]

### When to use the two pointers technique
* It's generally applied to linear data structures, such as **arrays, strings, linked lists** 
* When we have sorted arrays or palindrome strings
* When the problem explicitly asks for a pair of values that satisfy a condition or a result that can be derived from two values