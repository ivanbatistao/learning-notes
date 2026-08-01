A common mistake is sitting down in front of the problem thinking: “I have to discover the algorithm.” That is too big.

Instead, ask smaller questions:

## What are they asking me?

Don’t think in code. Explain it in your own words.

## What information do I have?

- Array?
- String?
- Is it sorted?
- Can there be duplicates?
- Are there constraints?

## What would the most obvious solution be?

It doesn’t matter if it’s O(n²). Brute force is part of the process.

## Why is that solution slow?

That’s where patterns begin to appear.

## What information am I computing twice?

That’s where an optimization appears.

## Is there any special property?

For example:
- sorted array
- unique elements
- window
- prefix
- cumulative sum

That is algorithmic thinking.

## Accept that you will look at solutions

Looking at a solution is not cheating. It’s like learning piano: first you imitate, then you understand, then you create.

A good rule:

- If you’ve spent 20–30 minutes thinking seriously
- you drew pictures
- you tried examples
- and you’re not making progress...

read the first hint. Not the whole solution. If it still doesn’t work, read a bit more.

## Learning happens afterward

The most important part happens after seeing the solution. Ask yourself:

- How did they know to do that?
- What observation was the key?
- What condition of the problem allowed that technique?
- How would I have arrived at it?

That is worth more than copying code.

## Keep a pattern journal

Not of exercises. Of ideas.

### Two Pointers

When does it appear?
- sorted array
- looking for pairs
- comparing extremes
- moving a boundary

### Hash Map

When does it appear?
- I need to know if I’ve seen something already
- counting frequencies
- searching quickly

### Sliding Window

When?
- subarrays
- substrings
- continuous window

Over time you start recognizing problems instead of inventing algorithms from scratch.

## Repeat problems

Solving a problem several times is not a waste of time. It is how you really internalize the idea.

A good strategy:

- Day 1: solve it
- Day 3: solve it again
- Day 7: solve it again
- Day 21: solve it again

The goal is to be able to write the solution without looking at it. Not from memory, but because you understood the idea.

## Write before coding

Before touching the keyboard, write something like:

```
Idea

1. Traverse the array.
2. Compare...
3. If X happens...
4. Then...
```

That forces your brain to think.

## Draw pictures

Especially with:
- two pointers
- trees
- linked lists
- BFS
- DFS

Many problems seem difficult because we try to imagine them in our heads.

## Do few exercises

You don’t need to do ten daily. I recommend something like:
- 1 problem per day (maximum 2)
- lots of time analyzing
- lots of time understanding

It is better to understand one exercise deeply than to solve five superficially.

## Celebrate small victories

For example:

Today I didn’t solve the problem, but I discovered that “when an array is sorted, often I can avoid checking every combination.” That is already an improvement.

## Think like a scientist

Not like a student. A scientist makes hypotheses:

- What happens if I move this pointer?
- Test it.
- Did it work? No. Why?
- Make another hypothesis.

That is exactly what solving algorithms is.

## A plan for the next 8 weeks

**Weeks 1–2:** Arrays and time complexity. Practice traversals, brute force, and simple exercises to describe the problem clearly before optimizing.

**Weeks 3–4:** Two Pointers. Solve several variants until you can recognize when a sorted array allows moving two indices instead of using two loops.

**Weeks 5–6:** Hash Maps and Sets. Learn to trade memory for speed in search and counting problems.

**Weeks 7–8:** Sliding Window. Focus on subarray and substring problems where a moving window avoids recalculating information.

Throughout the process:
- read the constraints before writing code
- do the brute force version first
- if you get stuck for 20–30 minutes, study the solution and explain it to yourself in your own words
- redo the most important problems several days later

## One last idea

Don’t ask “Did I solve this problem?”. Ask “Did I learn an idea that I will recognize in the next problem?”.

If each exercise leaves you with a new idea, even if you needed help, you are progressing. Over time you will move from “how do I solve this problem?” to “this looks like a two-pointers problem” or “here a hash map would avoid repeated work.” That mindset shift is a clear sign of algorithmic thinking.
