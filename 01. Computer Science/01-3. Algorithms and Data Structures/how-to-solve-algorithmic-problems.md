# How to solve algorithmic problems

A systematic approach to tackling algorithmic problems with clarity and confidence.

## 1. Understanding the Problem

### Read Carefully
- Read the problem statement multiple times
- Identify what is given (inputs) and what needs to be found (outputs)
- Look for constraints and edge cases mentioned

### Ask Clarifying Questions
- What are the input ranges and types?
- Are there time or space constraints?
- Can the input be empty or have special values?
- Should I handle negative numbers, zeros, duplicates?

### Restate the Problem
- Write down the problem in your own words
- This helps confirm you understand it correctly

## 2. Analyze the Problem

### Identify the Problem Type
- **Array/List problems**: searching, sorting, sliding window, two pointers
- **String problems**: pattern matching, manipulation, subsequences
- **Tree problems**: traversal, searching, construction
- **Graph problems**: pathfinding, cycles, connectivity
- **Dynamic Programming**: optimization with overlapping subproblems
- **Math problems**: number theory, combinatorics

### Look for Patterns
- Are there similar problems you've seen before?
- What data structures might be useful?
- Can you break the problem into smaller subproblems?

### Work Through Examples
- Trace through the examples manually
- Create your own test cases
- Identify edge cases (empty input, single element, duplicates, negatives, etc.)

## 3. Plan Your Approach

### Brute Force First
- Start with the simplest solution even if it's not optimal
- This helps you understand the problem better
- Later optimize if needed

### Think About Complexity
- Consider time complexity: O(1), O(log n), O(n), O(n log n), O(n²), O(2ⁿ)
- Consider space complexity
- Can you optimize further?

### Choose a Strategy
- **Greedy**: Make locally optimal choices
- **Divide & Conquer**: Break problem into subproblems
- **Dynamic Programming**: Store results to avoid recalculation
- **Two Pointers**: Use two references to traverse data
- **Sliding Window**: Maintain a window of elements
- **Backtracking**: Explore all possibilities and undo choices

## 4. Code the Solution

### Structure
1. Handle edge cases and invalid inputs first
2. Implement the main logic
3. Test with examples

### Best Practices
- Use clear variable names
- Add comments for complex logic
- Break into helper functions if needed
- Validate assumptions about input

## 5. Test and Debug

### Run Test Cases
- Test with provided examples
- Test edge cases
- Test with large inputs if time permits

### Debug if Needed
- Print intermediate values
- Step through code mentally or with a debugger
- Check boundary conditions and loop iterations

## 6. Optimize (if needed)

### Identify Bottlenecks
- Which part of the code is slowest?
- Can you use better data structures?
- Can you reduce redundant operations?

### Common Optimizations
- Use hash maps for O(1) lookups instead of O(n) searches
- Use two pointers instead of nested loops
- Use sliding window for substring problems
- Memoization for recursive problems

## 7. Communicate Your Solution

- Explain your approach clearly
- Discuss time and space complexity
- Mention edge cases you handled
- Be open to feedback and alternative approaches

## Problem-Solving Checklist

- [ ] Understand the problem completely
- [ ] Identify the problem type/category
- [ ] Work through examples manually
- [ ] Plan approach before coding
- [ ] Code with clarity
- [ ] Test edge cases
- [ ] Verify time/space complexity
- [ ] Optimize if possible
- [ ] Review and refactor

## Common Patterns to Know

Refer to these when encountering similar problems:
- [[sliding-window|Sliding Window]]
- [[two-pointers|Two Pointers]]
- [[binary-search|Binary Search]]
- [[dfs-bfs|DFS/BFS]]
- [[backtracking|Backtracking]]
- [[sorting-algorithms|Sorting Algorithms]]
- [[recursion|Recursion]]

## DSA Thinking Frameworks

Use these thinking steps before choosing an algorithm or pattern:

- Translate the problem: turn the prompt into clear input, output, and goal statements. Keep the focus on what the question is really asking before you choose an approach.
- Match the input shape: identify the structure first — array/list/string, linked list, tree/graph, grid/matrix, or intervals. This helps narrow the pattern search quickly.
- Spot the clues: keywords and constraints in the problem text point to likely patterns. Sorted input, contiguous ranges, top-k, next greater, shortest path, duplicates, and bounds often suggest two pointers, sliding window, heap, monotonic stack, or BFS.
- Start with brute force: write the simplest correct solution first, then look for repeated work, reusable state, and the right pattern to optimize.
- Define the invariant: decide what must remain true while the algorithm runs. Invariants are essential for window-based, ordered, or visited-state approaches.
- Dry run the edge cases: test your idea on tiny inputs before coding. Check empty input, one item, duplicates, negatives, and off-by-one behavior.

## No intentes descubrir la solución completa

Un error común es sentarse frente al problema pensando: “Tengo que descubrir el algoritmo.” Eso es demasiado grande.

En lugar de eso, haz preguntas más pequeñas:

### ¿Qué me están pidiendo?

No pienses en código. Explícalo con tus palabras.

### ¿Qué información tengo?

- ¿Array?
- ¿String?
- ¿Está ordenado?
- ¿Puede haber duplicados?
- ¿Hay restricciones?

### ¿Cuál sería la solución más obvia?

No importa si es O(n²). La fuerza bruta es parte del proceso.

### ¿Por qué esa solución es lenta?

Ahí empiezan a aparecer los patrones.

### ¿Qué información estoy calculando dos veces?

Ahí aparece una optimización.

### ¿Hay alguna propiedad especial?

Por ejemplo:
- array ordenado
- elementos únicos
- ventana
- prefijo
- suma acumulada

Eso es pensamiento algorítmico.

## Acepta que vas a mirar soluciones

Mirar una solución no es hacer trampa. Es como aprender piano: primero imitas, después entiendes, después creas.

Una buena regla:

- Si llevas 20–30 minutos pensando seriamente
- hiciste dibujos
- probaste ejemplos
- y no avanzas...

lee la primera pista. No toda la solución. Si todavía no sale, lee un poco más.

## El aprendizaje ocurre después

Lo más importante ocurre después de ver la solución. Pregúntate:

- ¿Cómo supieron hacer eso?
- ¿Qué observación fue la clave?
- ¿Qué condición del problema permitió esa técnica?
- ¿Cómo habría llegado yo?

Eso vale más que copiar código.

## Lleva un diario de patrones

No de ejercicios. De ideas.

### Two Pointers

¿Cuándo aparece?
- Array ordenado
- Buscar pares
- Comparar extremos
- Mover una frontera

### Hash Map

¿Cuándo aparece?
- Necesito saber si ya vi algo
- Contar frecuencias
- Buscar rápidamente

### Sliding Window

¿Cuándo?
- Subarrays
- Substrings
- Ventana continua

Con el tiempo empiezas a reconocer problemas en lugar de inventar algoritmos desde cero.

## Repite problemas

Hacer un problema varias veces no es perder el tiempo. Es la forma en que realmente internalizas la idea.

Una buena estrategia:

- Día 1: resolver
- Día 3: resolver otra vez
- Día 7: resolver otra vez
- Día 21: resolver otra vez

La meta es poder escribir la solución sin verla. No por memoria, sino porque entendiste la idea.

## Escribe antes de programar

Antes de tocar el teclado, escribe algo como:

```
Idea

1. Recorro el array.
2. Comparo...
3. Si ocurre X...
4. Entonces...
```

Eso obliga a tu cerebro a pensar.

## Haz dibujos

Especialmente con:
- dos punteros
- árboles
- listas enlazadas
- BFS
- DFS

Muchos problemas parecen difíciles porque intentamos imaginarlos en la cabeza.

## Haz pocos ejercicios

No necesitas hacer diez diarios. Recomiendo algo como:
- 1 problema por día (máximo 2)
- mucho tiempo analizando
- mucho tiempo entendiendo

Es mejor entender profundamente un ejercicio que resolver cinco superficialmente.

## Celebra pequeñas victorias

Por ejemplo:

Hoy no resolví el problema, pero descubrí que “cuando un array está ordenado muchas veces puedo evitar revisar todas las combinaciones.” Eso ya es una mejora.

## Piensa como un científico

No como un estudiante. Un científico hace hipótesis:

- ¿Qué pasa si muevo este puntero?
- Prueba.
- ¿Funcionó? No. ¿Por qué?
- Hace otra hipótesis.

Eso es exactamente resolver algoritmos.

## Un plan para las próximas 8 semanas

**Semanas 1–2:** Arrays y complejidad temporal. Practica recorridos, fuerza bruta y ejercicios sencillos para describir claramente el problema antes de optimizar.

**Semanas 3–4:** Two Pointers. Resuelve varias variantes hasta que puedas reconocer cuándo un arreglo ordenado permite mover dos índices en lugar de usar dos bucles.

**Semanas 5–6:** Hash Maps y Sets. Aprende a intercambiar memoria por velocidad en problemas de búsqueda y conteo.

**Semanas 7–8:** Sliding Window. Enfócate en problemas de subarrays y substrings donde una ventana móvil evita recalcular información.

Durante todo el proceso:
- lee las restricciones antes de escribir código
- haz la versión de fuerza bruta primero
- si te bloqueas durante 20–30 minutos, estudia la solución y explícatela con tus propias palabras
- repite los problemas más importantes varios días después

## Una última idea

No preguntes “¿Pude resolver este problema?”. Pregunta “¿Aprendí una idea que podré reconocer en el próximo problema?”.

Si cada ejercicio te deja una idea nueva, aunque hayas necesitado ayuda, estás progresando. Con el tiempo pasarás de “¿cómo resuelvo este problema?” a “esto se parece a un problema de dos punteros” o “aquí un hash map evitaría trabajo repetido”. Ese cambio de mentalidad es una señal clara de pensamiento algorítmico.

## Problem-Solving Checklist

- [ ] Understand the problem completely
- [ ] Identify the problem type/category
- [ ] Work through examples manually
- [ ] Plan approach before coding
- [ ] Code with clarity
- [ ] Test edge cases
- [ ] Verify time/space complexity
- [ ] Optimize if possible
- [ ] Review and refactor
