### What's Functional Programming?

Functional programming is a programming paradigm based on the mathematical concept of a function: a relation that receives zero or more arguments and always returns a result.

#### Principles of Functional Programming

-  **Determinism:** A function should always return the same result when called with the same arguments
-  **No side effects (immutability):** In pure functional programming, values are never modified. Instead of mutating existing data, new values are created from previous ones
-  **Functions are first-class citizens:** Functions are treated like any other value. They can be assigned to variables, passed as arguments, and returned from other functions
-  **Function composition:** The process of combining two or more functions so that the output of one function becomes the input of the next

   ##### Mathematical Definition

   Function composition is the process of combining two or more functions into a single function. The output of one function becomes the input of another, allowing us to build more complex behavior from small, reusable functions.

   Suppose we have the following mathematical functions:

   $$
   f(x) = 2x + 3
   \qquad\text{and}\qquad
   g(x) = x^2
   $$

   **Finding \(f(g(x))\)**

   Substitute \(g(x)\) into \(f(x)\):

   $$
   f(g(x)) = f(x^2)
   $$

   $$
   f(g(x)) = 2(x^2) + 3 = 2x^2 + 3
   $$

   **Finding \(g(f(x))\)**

   Substitute \(f(x)\) into \(g(x)\):

   $$
   g(f(x)) = g(2x + 3)
   $$

   $$
   g(f(x)) = (2x + 3)^2
   $$

   $$
   g(f(x)) = 4x^2 + 12x + 9
   $$

   **Evaluating with \(x = 4\)**

   First, evaluate \(g(4)\):

   $$
   g(4) = 4^2 = 16
   $$

   Then evaluate \(f(16)\):

   $$
   f(16) = 2(16) + 3 = 35
   $$

   Therefore,

   $$
   f(g(4)) = 35
   $$

   

   ##### Examples

   ```javascript
   // Base functions
   const doubleAndAddThree = x => (2 * x) + 3;
   const square = x => x ** 2;

   // f(g(x)) -> Squares first, then doubles and adds three
   const fOfG = x => doubleAndAddThree(square(x));
   console.log(fOfG(4)); // 35

   // g(f(x)) -> Doubles and adds three first, then squares
   const gOfF = x => square(doubleAndAddThree(x));
   console.log(gOfF(4)); // 121
   ```

   Notice that **the order of composition matters**:

   - **f(g(x))** → Square first, then double and add three.
   - **g(f(x))** → Double and add three first, then square.

   ##### General Function Composition

   Instead of composing functions manually every time, functional programming often defines a generic `compose` function.

   ```javascript
   // Applies functions from right to left
   const compose = (...funcs) =>
     x => funcs.reduceRight((value, f) => f(value), x);

   // Utility functions
   const subtractOne = x => x - 1;
   const triple = x => x * 3;
   const formatText = x => `Final result: ${x}`;

   // Build the composition pipeline
   const complexOperation = compose(
     formatText,
     triple,
     subtractOne
   );

   console.log(complexOperation(5));
   // Output: "Final result: 12"
   ```

   Execution flow:

   ```text
   compose(formatText, triple, subtractOne)(5)

   5
   ↓ subtractOne
   4
   ↓ triple
   12
   ↓ formatText
   "Final result: 12"
   ```

   The `compose` function applies functions **from right to left**, making it easy to build complex operations from small, reusable functions.

