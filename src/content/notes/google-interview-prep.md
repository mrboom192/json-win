---
title: Google interview prep
date: 2026-12-09
description: A 30-day C++17 coding interview plan with linked practice problems and timed mocks.
draft: false
---

Spend the first 25 days building up your data structures and algorithms practice, then use the last five for timed interviews and targeted review. Budget about 2.5–4 hours a day and use C++17 throughout. This is an independent study plan for Google L4 interview prep, adapted from the [30-day C++ curriculum](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/01-study-plans/STUDY-PLAN-30-DAYS.md).

## How to practice

1. **Recall (15 minutes).** Rebuild yesterday’s key invariant or template from memory.
2. **Study (30–45 minutes).** Dry-run one example and explain why the approach works.
3. **Solve (90–120 minutes).** Start with the LeetCode problem, then attempt the C++ exercise before reading its implementation. State the brute-force approach, explain your optimization, and code it without notes.
4. **Review (20–30 minutes).** Test a normal case, a boundary case, and a case that could break your approach. Record the mistake you made and revisit it after 1, 3, and 7 days.

## Week 1 · Arrays, hashing, and strings

### Day 1 · Arrays and scan invariants

- **Practice** · [Range sum query immutable](https://leetcode.com/problems/range-sum-query-immutable/) and [Longest increasing contiguous subarray](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day1-arrays-prefix-sums/08-longest-increasing-contiguous-subarray.cpp)
- **Optional** · [Split gold chain fairly](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day1-arrays-prefix-sums/02-split-gold-chain-fairly.cpp)
- **Review** · Define what a prefix entry represents and test a range that starts at index zero.

### Day 2 · Prefix state and hash maps

- **Practice** · [Subarray sum equals k](https://leetcode.com/problems/subarray-sum-equals-k/) and [Count subarrays with a target sum](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day2-subarrays-hashing-topk/01-count-subarrays-target-sum.cpp)
- **Optional** · [Max sum subarray equal endpoints](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day1-arrays-prefix-sums/04-max-sum-subarray-equal-endpoints.cpp)
- **Review** · Explain why negative numbers make a shrinking window unreliable for this sum.

### Day 3 · Sliding windows

- **Practice** · [Longest substring without repeating characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) and [Shortest subarray k distinct](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day11-heaps-kway-sliding-window/03-shortest-subarray-k-distinct.cpp)
- **Optional** · [Minimum window substring](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day2-subarrays-hashing-topk/07-minimum-window-substring.cpp)
- **Review** · State when the window becomes invalid and what permits the left pointer to advance.

### Day 4 · Hashing and counting

- **Practice** · [Group anagrams](https://leetcode.com/problems/group-anagrams/) and [Reconstruct array from doubled shuffle](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day11-heaps-kway-sliding-window/07-reconstruct-array-from-doubled-shuffle.cpp)
- **Optional** · [Largest subset common digit](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day1-arrays-prefix-sums/01-largest-subset-common-digit.cpp)
- **Review** · Choose a canonical key and account for duplicates.

### Day 5 · Matrices and range updates

- **Practice** · [Range sum query 2D immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/) and [Apply range overwrite queries](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day1-arrays-prefix-sums/07-apply-range-overwrite-queries.cpp)
- **Optional** · [Simulate inplace cellular state](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day4-graph-bfs-dfs/01-simulate-inplace-cellular-state.cpp)
- **Review** · Write out the corner terms for a rectangle query and test a one-cell rectangle.

### Day 6 · String matching

- **Practice** · [Find the index of the first occurrence in a string](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) and [Merge overlapping screenshots](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day15-gap-fillers/03-merge-overlapping-screenshots.cpp)
- **Optional** · [Detect remove matched words stream](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day6-design-data-structures/02-detect-remove-matched-words-stream.cpp)
- **Review** · Explain where the search resumes after a partial match fails.

### Day 7 · String parsing and matching

- **Practice** · [Decode string](https://leetcode.com/problems/decode-string/) and [Decompress nested repeats](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day7-strings-backtracking-mixed/01-decompress-nested-repeats.cpp)
- **Optional** · [Best matching binary pattern wildcards](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day14-interactive-game-math-misc/04-best-matching-binary-pattern-wildcards.cpp)
- **Review** · Dry-run nested repeats and check how the parser handles multiple digits.

## Week 2 · Lists, stacks, search, and scheduling

### Day 8 · Linked lists and references

- **Practice** · [Reverse linked list](https://leetcode.com/problems/reverse-linked-list/) and [Linked list odd or even length](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day8-trees-linkedlists/02-linked-list-odd-or-even-length.cpp)
- **Optional** · [Implement LRU cache](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day6-design-data-structures/01-implement-lru-cache.cpp)
- **Review** · Trace the next pointers on a two-node list before changing any links.

### Day 9 · Stacks and boundaries

- **Practice** · [Daily temperatures](https://leetcode.com/problems/daily-temperatures/) and [Largest single color rectangle](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day15-gap-fillers/04-largest-single-color-rectangle.cpp)
- **Optional** · [Decompress nested repeats](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day7-strings-backtracking-mixed/01-decompress-nested-repeats.cpp)
- **Review** · Explain when a stack entry has found its answer and what happens on ties.

### Day 10 · Binary search and monotone answers

- **Practice** · [Binary search](https://leetcode.com/problems/binary-search/) and [Min threshold enabling grid path](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day10-binary-search-geometry/01-min-threshold-enabling-grid-path.cpp)
- **Optional** · [Median of merged RLE arrays](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day11-heaps-kway-sliding-window/06-median-of-merged-rle-arrays.cpp)
- **Review** · State the monotone predicate and test the first and last feasible answers.

### Day 11 · Intervals and greedy scheduling

- **Practice** · [Merge intervals](https://leetcode.com/problems/merge-intervals/) and [Min rooms needed](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day3-intervals-sweep-line/01-min-rooms-needed.cpp)
- **Optional** · [Oncall rotation coverage](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day15-gap-fillers/08-oncall-rotation-coverage.cpp)
- **Review** · Decide how touching endpoints should be treated before sorting events.

### Day 12 · Resource scheduling and geometry

- **Practice** · [Car pooling](https://leetcode.com/problems/car-pooling/) and [Assign meetings to rooms with delays](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day3-intervals-sweep-line/08-assign-meetings-to-rooms-with-delays.cpp)
- **Optional** · [Balanced cut overlap squares union area](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day10-binary-search-geometry/05-balanced-cut-overlap-squares-union-area.cpp)
- **Review** · Trace what happens when a pickup and a drop-off occur at the same location.

### Day 13 · Heaps and best-first search

- **Practice** · [Kth largest element in an array](https://leetcode.com/problems/kth-largest-element-in-an-array/) and [K pairs smallest sums](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day11-heaps-kway-sliding-window/04-k-pairs-smallest-sums.cpp)
- **Optional** · [Top k subset sums descending](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day11-heaps-kway-sliding-window/02-top-k-subset-sums-descending.cpp)
- **Review** · Explain what the heap contains after each insertion and test duplicate ranks.

### Day 14 · Sliding rank and indexed design

- **Practice** · [Find median from data stream](https://leetcode.com/problems/find-median-from-data-stream/) and [Sliding window average excluding top k](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day11-heaps-kway-sliding-window/05-sliding-window-average-excluding-top-k.cpp)
- **Optional** · [Waitlist APIS](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day12-design-II/02-waitlist-apis.cpp)
- **Review** · State the size and ordering invariants across the two heaps.

## Week 3 · Backtracking, trees, and graphs

### Day 15 · Backtracking and generation

- **Practice** · [Word search](https://leetcode.com/problems/word-search/) and [Generate all subsets with duplicates](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day14-interactive-game-math-misc/08-generate-all-subsets-with-duplicates.cpp)
- **Optional** · [Next closest time](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day7-strings-backtracking-mixed/07-next-closest-time.cpp)
- **Review** · Show where you restore visited state after exploring a branch.

### Day 16 · Trees and ancestors

- **Practice** · [Binary tree level order traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) and [Right side view binary tree](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day8-trees-linkedlists/05-right-side-view-binary-tree.cpp)
- **Optional** · [Cheapest common ancestor](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day8-trees-linkedlists/01-cheapest-common-ancestor.cpp)
- **Review** · Trace the queue at the boundary between levels.

### Day 17 · Tree DP and tries

- **Practice** · [Implement trie prefix tree](https://leetcode.com/problems/implement-trie-prefix-tree/) and [Distance sum from every tree node](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day8-trees-linkedlists/04-distance-sum-from-every-tree-node.cpp)
- **Optional** · [Autocomplete trie topk](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day12-design-II/10-autocomplete-trie-topk.cpp)
- **Review** · Separate the state stored at a trie node from the state carried by a tree traversal.

### Day 18 · Range queries and ordering

- **Practice** · [Range sum query mutable](https://leetcode.com/problems/range-sum-query-mutable/) and [Count smaller elements to right](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day9-dynamic-programming/04-count-smaller-elements-to-right.cpp)
- **Optional** · [Stream triplet within distance](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day15-gap-fillers/01-stream-triplet-within-distance.cpp)
- **Review** · Write down which ranges an update touches and compare update and query costs.

### Day 19 · Graph traversal

- **Practice** · [Number of islands](https://leetcode.com/problems/number-of-islands/) and [Distance to nearest taxi grid](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day4-graph-bfs-dfs/08-distance-to-nearest-taxi-grid.cpp)
- **Optional** · [Clone graph](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day4-graph-bfs-dfs/09-clone-graph.cpp)
- **Review** · Explain when a node is marked visited and why multi-source BFS starts with all sources in the queue.

### Day 20 · Weighted and state paths

- **Practice** · [Network delay time](https://leetcode.com/problems/network-delay-time/) and [Minimize max height grid path](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day10-binary-search-geometry/02-minimize-max-height-grid-path.cpp)
- **Optional** · [Shortest path through required node](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day5-graph-shortestpath-unionfind/03-shortest-path-through-required-node.cpp)
- **Review** · Compare additive distance with the maximum edge cost along a path.

### Day 21 · Dependencies and connectivity

- **Practice** · [Course schedule II](https://leetcode.com/problems/course-schedule-ii/) and [Find all recipes producible](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day13-topo-graph-variants/01-find-all-recipes-producible.cpp)
- **Optional** · [Earliest fully connected time](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day5-graph-shortestpath-unionfind/04-earliest-fully-connected-time.cpp)
- **Review** · Trace in-degree changes and explain how you detect an unresolved cycle.

## Days 22–25 · Dynamic programming and design

### Day 22 · Linear DP and LIS

- **Practice** · [House robber](https://leetcode.com/problems/house-robber/) and [LIS adjacent diff at most k](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day15-gap-fillers/02-lis-adjacent-diff-at-most-k.cpp)
- **Optional** · [Odd even jump](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day15-gap-fillers/12-odd-even-jump.cpp)
- **Review** · Define the DP state and base case before coding the recurrence.

### Day 23 · Knapsack, grid and sequence DP

- **Practice** · [Coin change](https://leetcode.com/problems/coin-change/) and [Optimize 01 to bounded knapsack](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day9-dynamic-programming/03-optimize-01-to-bounded-knapsack.cpp)
- **Optional** · [Maximize coins tokens jumping](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day9-dynamic-programming/01-maximize-coins-tokens-jumping.cpp)
- **Review** · Explain how the iteration order controls whether a choice can be reused.

### Day 24 · Advanced DP and game states

- **Practice** · [Burst balloons](https://leetcode.com/problems/burst-balloons/) and [Determine winner stack merging game](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day14-interactive-game-math-misc/03-determine-winner-stack-merging-game.cpp)
- **Optional** · [Odd even jump](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day15-gap-fillers/12-odd-even-jump.cpp)
- **Review** · Identify the final action inside an interval and use it to split the recurrence.

### Day 25 · Design, maths and randomness

- **Practice** · [LRU cache](https://leetcode.com/problems/lru-cache/) and [Batched undo redo document properties](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day12-design-II/03-batched-undo-redo-document-properties.cpp)
- **Optional** · [Random tree node and leaf](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day15-gap-fillers/06-random-tree-node-and-leaf.cpp)
- **Review** · Trace an update and an eviction. Explain why a hash map and linked list work together.

## Days 26–30 · Timed mocks and review

Use an unfamiliar problem for each mock. Pick one from the day's links if it is new to you. Spend 5 minutes clarifying, 5 outlining your approach, 22 coding, 10 testing, and 3 explaining complexity. Afterwards, replay the step that cost the most time.

### Day 26 · Mixed retrieval for arrays and strings

- **Practice** · [Sliding window maximum](https://leetcode.com/problems/sliding-window-maximum/) and [Bank maximize customers](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day15-gap-fillers/09-bank-maximize-customers.cpp)
- **Optional** · [Merge overlapping screenshots](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day15-gap-fillers/03-merge-overlapping-screenshots.cpp)
- **Review** · Run a 45-minute mock and record the first clue you missed.

### Day 27 · Mixed retrieval for graphs and trees

- **Practice** · [Clone graph](https://leetcode.com/problems/clone-graph/) and [Signal propagation time](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day13-topo-graph-variants/04-signal-propagation-time.cpp)
- **Optional** · [Determine reporting relationships](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day5-graph-shortestpath-unionfind/06-determine-reporting-relationships.cpp)
- **Review** · Run a 45-minute mock and test a disconnected case or a cycle where relevant.

### Day 28 · Mixed retrieval for design and DP

- **Practice** · [Partition equal subset sum](https://leetcode.com/problems/partition-equal-subset-sum/) and [Logger top k messages](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day12-design-II/07-logger-top-k-messages.cpp)
- **Optional** · [Kth largest element in stream](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day11-heaps-kway-sliding-window/08-kth-largest-element-in-stream.cpp)
- **Review** · Run a 45-minute mock and reimplement a previous DP recurrence from memory.

### Day 29 · Mock interview and repair

- **Practice** · [Search in rotated sorted array](https://leetcode.com/problems/search-in-rotated-sorted-array/) and [Balanced cut nonoverlap squares](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day10-binary-search-geometry/04-balanced-cut-nonoverlap-squares.cpp)
- **Optional** · [Min travel time optional meeting point](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day13-topo-graph-variants/06-min-travel-time-optional-meeting-point.cpp)
- **Review** · Run a 45-minute mock, then redo the weakest step without notes.

### Day 30 · Final readiness and transfer

- **Practice** · [Valid parentheses](https://leetcode.com/problems/valid-parentheses/) and [Parity alternation range queries](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day12-design-II/09-parity-alternation-range-queries.cpp)
- **Optional** · [Find feature activation order](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/04-practice/problems/day13-topo-graph-variants/03-find-feature-activation-order.cpp)
- **Review** · Run a final 45-minute mock, rehearse two behavioral stories, and confirm the interview logistics.

## Readiness check

On two separate days, solve an unfamiliar medium problem in 45 minutes. Explain the invariant, give the time and space complexity, and test your implementation out loud. Before interview day, rehearse two stories using the [behavioral interview guide](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/00-start-here/GOOGLINESS-ANSWERS.md) and review the [edge-case checklist](https://github.com/goyalgitesh/dsa-prep-gl4/blob/main/gl4/google-interview-prep-cpp/01-study-plans/25-day-plan/03-EDGE-CASE-MASTER.md).
