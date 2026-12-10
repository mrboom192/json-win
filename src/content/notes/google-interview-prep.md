---
title: Google interview prep
date: 2026-12-09
description: A 30-day C++17 coding interview plan with linked practice problems and timed mocks.
color: "#EA4335"
draft: false
titleModel: /models/google-logo.glb
titleModelFrontView: true
titleModelZoom: 0.65
---

Spend the first 25 days building up your data structures and algorithms practice, then use the last five for timed interviews and targeted review. Budget about 2.5–4 hours a day and use C++17 throughout. This is an independent study plan for Google L4 interview prep.

## How to practice

1. **Recall (15 minutes).** Rebuild yesterday’s key invariant or template from memory.
2. **Study (30–45 minutes).** Dry-run one example and explain why the approach works.
3. **Solve (90–120 minutes).** Attempt both practice problems before reading their solutions. Try the supplementary problem if time permits. State the brute-force approach, explain your optimization, and code it without notes.
4. **Review (20–30 minutes).** Test a normal case, a boundary case, and a case that could break your approach. Record the mistake you made and revisit it after 1, 3, and 7 days.

## Week 1 · Arrays, hashing, and strings

### Day 1 · Arrays and scan invariants

- **Practice** · [Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) and [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)
- **Supplementary** · [Longest Continuous Increasing Subsequence](https://leetcode.com/problems/longest-continuous-increasing-subsequence/)
- **Review** · Define what a prefix entry represents and test a range that starts at index zero.

### Day 2 · Prefix state and hash maps

- **Practice** · [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) and [Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/)
- **Supplementary** · [Contiguous Array](https://leetcode.com/problems/contiguous-array/)
- **Review** · Explain why negative numbers make a shrinking window unreliable for this sum.

### Day 3 · Sliding windows

- **Practice** · [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) and [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)
- **Supplementary** · [Permutation in String](https://leetcode.com/problems/permutation-in-string/)
- **Review** · State when the window becomes invalid and what permits the left pointer to advance.

### Day 4 · Hashing and counting

- **Practice** · [Group Anagrams](https://leetcode.com/problems/group-anagrams/) and [Two Sum](https://leetcode.com/problems/two-sum/)
- **Supplementary** · [Find Original Array From Doubled Array](https://leetcode.com/problems/find-original-array-from-doubled-array/)
- **Review** · Choose a canonical key and account for duplicates.

### Day 5 · Matrices and range updates

- **Practice** · [Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/) and [Range Addition II](https://leetcode.com/problems/range-addition-ii/)
- **Supplementary** · [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/)
- **Review** · Write out the corner terms for a rectangle query and test a one-cell rectangle.

### Day 6 · String matching

- **Practice** · [Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) and [Repeated Substring Pattern](https://leetcode.com/problems/repeated-substring-pattern/)
- **Supplementary** · [Shortest Palindrome](https://leetcode.com/problems/shortest-palindrome/)
- **Review** · Explain where the search resumes after a partial match fails.

### Day 7 · String parsing and matching

- **Practice** · [Decode String](https://leetcode.com/problems/decode-string/) and [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/)
- **Supplementary** · [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/)
- **Review** · Dry-run nested repeats and check how the parser handles multiple digits.

## Week 2 · Lists, stacks, search, and scheduling

### Day 8 · Linked lists and references

- **Practice** · [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) and [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/)
- **Supplementary** · [Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)
- **Review** · Trace the next pointers on a two-node list before changing any links.

### Day 9 · Stacks and boundaries

- **Practice** · [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) and [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/)
- **Supplementary** · [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/)
- **Review** · Explain when a stack entry has found its answer and what happens on ties.

### Day 10 · Binary search and monotone answers

- **Practice** · [Binary Search](https://leetcode.com/problems/binary-search/) and [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/)
- **Supplementary** · [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
- **Review** · State the monotone predicate and test the first and last feasible answers.

### Day 11 · Intervals and greedy scheduling

- **Practice** · [Merge Intervals](https://leetcode.com/problems/merge-intervals/) and [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/)
- **Supplementary** · [Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/)
- **Review** · Decide how touching endpoints should be treated before sorting events.

### Day 12 · Resource scheduling and geometry

- **Practice** · [Car Pooling](https://leetcode.com/problems/car-pooling/) and [Meeting Rooms III](https://leetcode.com/problems/meeting-rooms-iii/)
- **Supplementary** · [My Calendar I](https://leetcode.com/problems/my-calendar-i/)
- **Review** · Trace what happens when a pickup and a drop-off occur at the same location.

### Day 13 · Heaps and best-first search

- **Practice** · [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) and [Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/)
- **Supplementary** · [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
- **Review** · Explain what the heap contains after each insertion and test duplicate ranks.

### Day 14 · Sliding rank and indexed design

- **Practice** · [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) and [Design a Food Rating System](https://leetcode.com/problems/design-a-food-rating-system/)
- **Supplementary** · [Sliding Window Median](https://leetcode.com/problems/sliding-window-median/)
- **Review** · State the size and ordering invariants across the two heaps.

## Week 3 · Backtracking, trees, and graphs

### Day 15 · Backtracking and generation

- **Practice** · [Word Search](https://leetcode.com/problems/word-search/) and [Subsets II](https://leetcode.com/problems/subsets-ii/)
- **Supplementary** · [Combination Sum](https://leetcode.com/problems/combination-sum/)
- **Review** · Show where you restore visited state after exploring a branch.

### Day 16 · Trees and ancestors

- **Practice** · [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) and [Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/)
- **Supplementary** · [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/)
- **Review** · Trace the queue at the boundary between levels.

### Day 17 · Tree DP and tries

- **Practice** · [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/) and [House Robber III](https://leetcode.com/problems/house-robber-iii/)
- **Supplementary** · [Sum of Distances in Tree](https://leetcode.com/problems/sum-of-distances-in-tree/)
- **Review** · Separate the state stored at a trie node from the state carried by a tree traversal.

### Day 18 · Range queries and ordering

- **Practice** · [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) and [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)
- **Supplementary** · [Range Module](https://leetcode.com/problems/range-module/)
- **Review** · Write down which ranges an update touches and compare update and query costs.

### Day 19 · Graph traversal

- **Practice** · [Number of Islands](https://leetcode.com/problems/number-of-islands/) and [01 Matrix](https://leetcode.com/problems/01-matrix/)
- **Supplementary** · [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)
- **Review** · Explain when a node is marked visited and why multi-source BFS starts with all sources in the queue.

### Day 20 · Weighted and state paths

- **Practice** · [Network Delay Time](https://leetcode.com/problems/network-delay-time/) and [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/)
- **Supplementary** · [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/)
- **Review** · Compare additive distance with the maximum edge cost along a path.

### Day 21 · Dependencies and connectivity

- **Practice** · [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) and [Find All Possible Recipes from Given Supplies](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/)
- **Supplementary** · [Redundant Connection](https://leetcode.com/problems/redundant-connection/)
- **Review** · Trace in-degree changes and explain how you detect an unresolved cycle.

## Days 22–25 · Dynamic programming and design

### Day 22 · Linear DP and LIS

- **Practice** · [House Robber](https://leetcode.com/problems/house-robber/) and [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/)
- **Supplementary** · [Number of Longest Increasing Subsequence](https://leetcode.com/problems/number-of-longest-increasing-subsequence/)
- **Review** · Define the DP state and base case before coding the recurrence.

### Day 23 · Knapsack, grid and sequence DP

- **Practice** · [Coin Change](https://leetcode.com/problems/coin-change/) and [Unique Paths](https://leetcode.com/problems/unique-paths/)
- **Supplementary** · [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/)
- **Review** · Explain how the iteration order controls whether a choice can be reused.

### Day 24 · Advanced DP and game states

- **Practice** · [Burst Balloons](https://leetcode.com/problems/burst-balloons/) and [Predict the Winner](https://leetcode.com/problems/predict-the-winner/)
- **Supplementary** · [Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/)
- **Review** · Identify the final action inside an interval and use it to split the recurrence.

### Day 25 · Design, maths and randomness

- **Practice** · [LRU Cache](https://leetcode.com/problems/lru-cache/) and [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/)
- **Supplementary** · [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/)
- **Review** · Trace an update and an eviction. Explain why a hash map and linked list work together.

## Days 26–30 · Timed mocks and review

Use an unfamiliar problem for each mock. Pick one from the day's links if it is new to you. Spend 5 minutes clarifying, 5 outlining your approach, 22 coding, 10 testing, and 3 explaining complexity. Afterwards, replay the step that cost the most time.

### Day 26 · Mixed retrieval for arrays and strings

- **Practice** · [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) and [Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/)
- **Supplementary** · [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)
- **Review** · Run a 45-minute mock and record the first clue you missed.

### Day 27 · Mixed retrieval for graphs and trees

- **Practice** · [Clone Graph](https://leetcode.com/problems/clone-graph/) and [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/)
- **Supplementary** · [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)
- **Review** · Run a 45-minute mock and test a disconnected case or a cycle where relevant.

### Day 28 · Mixed retrieval for design and DP

- **Practice** · [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) and [Target Sum](https://leetcode.com/problems/target-sum/)
- **Supplementary** · [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/)
- **Review** · Run a 45-minute mock and reimplement a previous DP recurrence from memory.

### Day 29 · Mock interview and repair

- **Practice** · [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) and [Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/)
- **Supplementary** · [Minimum Limit of Balls in a Bag](https://leetcode.com/problems/minimum-limit-of-balls-in-a-bag/)
- **Review** · Run a 45-minute mock, then redo the weakest step without notes.

### Day 30 · Final readiness and transfer

- **Practice** · [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) and [Special Array II](https://leetcode.com/problems/special-array-ii/)
- **Supplementary** · [Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/)
- **Review** · Run a final 45-minute mock, rehearse two behavioral stories, and confirm the interview logistics.

## Readiness check

On two separate days, solve an unfamiliar medium problem in 45 minutes. Explain the invariant, give the time and space complexity, and test your implementation out loud. Before interview day, rehearse two behavioral stories and review your edge cases, including minimum input sizes, duplicates, and overflow.

[Google Logo](https://sketchfab.com/3d-models/google-logo-7e904bea654b40d7861c84a7cb5cc969) by Anthony Yanez, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
