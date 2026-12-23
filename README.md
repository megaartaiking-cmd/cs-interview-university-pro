# CS Interview University — Pro

![Status](https://img.shields.io/badge/status-active-brightgreen) ![Focus](https://img.shields.io/badge/focus-interview%20prep-blue) ![License](https://img.shields.io/badge/license-MIT-green)

> A complete computer science study plan to ace software engineering interviews.

Premium AI agent skills: https://www.agensi.io/creators/ahmad-hasnain

Interview success is not talent; it is a syllabus, practiced deliberately. This plan covers data structures, algorithms, complexity, system design, and behavioral preparation in a weekly structure you can actually sustain — whether you have twelve weeks or twelve months.

## Table of Contents

- [How to Use This Plan](#how-to-use-this-plan)
- [Complexity Analysis](#complexity-analysis)
- [Data Structures](#data-structures)
- [Algorithms and Patterns](#algorithms-and-patterns)
- [System Design](#system-design)
- [Behavioral Preparation](#behavioral-preparation)
- [Weekly Schedule](#weekly-schedule)
- [Practice Method](#practice-method)
- [Mock Interview Checklist](#mock-interview-checklist)
- [Resource Categories](#resource-categories)
- [Contributing](#contributing)
- [License](#license)

## How to Use This Plan

1. Pick a timeline: 12 weeks standard, 6 weeks intensive, 24 weeks relaxed.
2. Learn each topic, implement it once, then solve problems.
3. Track every problem: pattern, mistake, revisit date.
4. Mock interview weekly from week three onward.

| Principle | Meaning |
|---|---|
| Patterns over problems | 15 patterns beat 500 memorized solutions |
| Implement before using | Build a hash map before trusting one |
| Speak while solving | Interviews grade communication too |
| Review beats volume | Re-solving failed problems locks learning |

## Complexity Analysis

| Notation | Name | Example |
|---|---|---|
| O(1) | Constant | Hash map lookup |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Scanning an array |
| O(n log n) | Linearithmic | Good sorting algorithms |
| O(n^2) | Quadratic | Nested loops over pairs |
| O(2^n) | Exponential | Naive subsets |

Checklist:

- [ ] State time and space complexity for every solution
- [ ] Know amortized analysis (dynamic arrays, hash maps)
- [ ] Recognize when input size hints at the intended complexity
- [ ] Estimate operations: 10^8 simple ops ≈ 1 second, roughly

## Data Structures

| Structure | Core operations | Interview uses |
|---|---|---|
| Array / string | Index, scan, two pointers | Most warm-up problems |
| Hash map / set | O(1) lookup | Counting, dedup, two-sum patterns |
| Linked list | Pointer manipulation | Reversal, cycle detection |
| Stack / queue | LIFO / FIFO | Parsing, BFS, monotonic stacks |
| Heap | Top-k, priority | Scheduling, medians |
| Binary tree / BST | Traversals, search | Recursion fluency |
| Trie | Prefix search | Autocomplete, word games |
| Graph | BFS, DFS, Dijkstra | Grids, dependencies, networks |
| Union-find | Connectivity | Components, cycle checks |
| Segment / Fenwick tree | Range queries | Advanced rounds |

Implement-from-scratch list:

- [ ] Dynamic array with resizing
- [ ] Hash map with chaining
- [ ] Linked list with insert/delete/reverse
- [ ] Binary search tree with traversals
- [ ] Heap with push/pop
- [ ] Graph with adjacency list and BFS/DFS
- [ ] LRU cache (map plus linked list)

## Algorithms and Patterns

| Pattern | Recognize it when… |
|---|---|
| Two pointers | Sorted array, pairs, palindromes |
| Sliding window | Subarray/substring with a condition |
| Binary search | Sorted data or answer-space search |
| BFS / DFS | Trees, grids, graphs |
| Backtracking | All combinations or permutations |
| Dynamic programming | Overlapping subproblems, optimal choices |
| Greedy | Local choice provably optimal |
| Intervals | Overlapping ranges, scheduling |
| Topological sort | Dependencies and ordering |
| Union-find | Dynamic connectivity |
| Bit manipulation | XOR tricks, subsets, flags |
| Prefix sums | Range sum queries |

Sorting and searching fluency:

- [ ] Binary search variants: first/last occurrence, rotated arrays
- [ ] Merge sort and quicksort: idea, complexity, stability
- [ ] Counting/radix sort: when linear sorting wins
- [ ] Dijkstra and Bellman-Ford: weighted shortest paths
- [ ] Minimum spanning tree: Kruskal and Prim

Dynamic programming progression:

1. Fibonacci and climbing stairs (1D state)
2. Knapsack family (capacity dimension)
3. Grid paths (2D state)
4. String DP: edit distance, subsequences
5. State compression for advanced rounds

## System Design

| Topic | Know cold |
|---|---|
| Scaling | Vertical vs horizontal, stateless services |
| Load balancing | Algorithms, health checks |
| Caching | Layers, TTL, invalidation |
| Databases | SQL vs NoSQL, indexes, sharding |
| Queues | Async work, idempotency |
| CDN | Static content near users |
| Consistency | Strong vs eventual |
| Rate limiting | Token bucket and friends |

Practice designs: URL shortener, chat app, news feed, video platform, file storage, AI chatbot. For each: requirements, estimates, API, data model, bottlenecks, failure modes.

## Behavioral Preparation

Prepare stories with the STAR structure: Situation, Task, Action, Result.

Story bank checklist:

- [ ] A hard technical problem you solved
- [ ] A disagreement and how you resolved it
- [ ] A failure and what changed afterward
- [ ] Leading without authority
- [ ] A tight deadline you met (or missed honestly)
- [ ] Helping a teammate grow
- [ ] Why this company, specifically

Rules: quantify results, own your role, keep each story under three minutes.

## Weekly Schedule

A 12-week plan at roughly 10 hours per week:

| Weeks | Focus | Problems/week |
|---|---|---|
| 1–2 | Arrays, strings, hash maps, complexity | 12 |
| 3–4 | Linked lists, stacks, queues, trees | 12 |
| 5–6 | Graphs, heaps, binary search | 12 |
| 7–8 | Dynamic programming, backtracking | 10 |
| 9 | Intervals, tries, union-find, bits | 10 |
| 10 | System design deep dives | 3 designs |
| 11 | Behavioral stories, company research | 2 mocks |
| 12 | Mixed timed sets, review mistakes | 15 |

Daily rhythm:

| Day | Session |
|---|---|
| Mon–Thu | 90 minutes: learn or solve |
| Fri | Review failed problems |
| Sat | Timed set or mock interview |
| Sun | Rest or light revision |

## Practice Method

For every problem:

1. Restate it and clarify constraints (2 minutes).
2. Brute force first; state its complexity.
3. Find the pattern; optimize deliberately.
4. Code cleanly with meaningful names.
5. Test: normal case, edge cases, empty input.
6. Log pattern, mistake, and revisit date.

Timeboxing: 25 minutes stuck means read a hint, not the solution. Re-solve from scratch two days later; only then count it learned.

Mistake journal columns: problem, pattern, where I got stuck, the key insight, revisit date, solved cleanly? (Y/N).

## Mock Interview Checklist

Before:

- [ ] Quiet room, camera and mic tested
- [ ] Plain editor or whiteboard ready
- [ ] Water, notebook, timer visible

During:

- [ ] Clarify before coding
- [ ] Think aloud; silence reads as stuck
- [ ] Start simple, then optimize
- [ ] Test your own code before declaring done
- [ ] Ask thoughtful questions at the end

After:

- [ ] Write down feedback within an hour
- [ ] Re-solve the problem cleanly
- [ ] Add weak patterns to next week's plan

## Resource Categories

| Category | Use for |
|---|---|
| Official language docs | Syntax and standard library mastery |
| University open courseware | Algorithms and systems depth |
| Problem platforms | Pattern practice with timers |
| System design primers | Architecture vocabulary |
| Mock interview services/peers | Communication under pressure |
| Company engineering blogs | Real-world trade-offs |

Choose one resource per category. Depth in few sources beats skimming many.

## Contributing

Improve the plan: better sequencing, sharper checklists, additional patterns. Keep everything original — no copied problem statements or solutions from platforms. Explain the teaching value of every change.

## License

Released under the MIT License. Study with it, teach from it, share it with attribution.
