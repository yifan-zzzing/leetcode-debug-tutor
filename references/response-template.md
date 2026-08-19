# Full response template

Use this order for a complete LeetCode explanation. Merge or omit a section only when it truly does not apply.

## 1. 题目要什么

Summarize the required output, continuity or ordering constraints, duplicate handling, indexing convention, and one small example.

## 2. 最直接的解法

Describe the brute-force thought process. Include short code only when it helps connect the user's current reasoning to the optimized method.

## 3. 为什么需要优化

Identify exactly what work repeats and why the resulting complexity is too high.

## 4. 优化思路怎么推出来

Derive the invariant, equation, pointer movement, traversal order, or state transition from the repeated work. Use a concrete input before symbolic notation.

## 5. 完整代码与逐行执行

Provide complete runnable code with descriptive variable names and restrained comments.

Immediately embed the interactive debugger beneath the code. The debugger replaces a separate prose section titled “代码的逐行执行.”

## 6. 参数、变量和关键代码为什么存在

For each item, explain:

- what value or state it stores;
- why the algorithm needs it;
- when it changes;
- what would break if it were removed or initialized differently.

## 7. 关键边界场景

Select only relevant cases such as empty input, one element, duplicates, negative values, overlapping ranges, off-by-one boundaries, or repeated state values.

## 8. 复杂度

Connect time complexity to iterations and lookup costs. Connect space complexity to stored data.

## 9. 记忆句

End with one reusable sentence, for example: “当前前缀和减去目标值，就是需要在历史中寻找的前缀和。”

## Debugger state checklist

For each execution step, define:

- highlighted code line;
- current input position;
- current variable snapshot;
- data-structure snapshot;
- the lookup or mutation performed;
- any newly found answer range or result;
- a one-sentence accessible description.

Use the same example as the explanation so the prose, code, and debugger never disagree.
