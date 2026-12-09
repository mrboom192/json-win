---
title: SpaceX interview prep
date: 2026-12-08
description: A seven-day study plan for C++ simulation engineering, performance, concurrency, and interview practice.
draft: false
---

Budget 2–3 hours per day. This independent study plan targets the Starlink C++ Simulations (GNC) job description, not an official interview syllabus. Confirm the exact role with the recruiter, since Starlink Mobile is a separate position.

For an initial recruiter screen, prioritize project explanations and motivation (70%) over technical drills (30%). Reverse that split for technical rounds.

## Day 1 · Recruiter preparation

- [ ] Practice a 60–90 second introduction.
- [ ] Prepare answers for why SpaceX and why simulation.
- [ ] Prepare a positive, truthful explanation for changing jobs.
- [ ] Review every line of the résumé and prepare three project stories: problem, personal contribution, design trade-offs, testing, and outcome.

**Review:** [SpaceX careers](https://www.spacex.com/careers/), [Starlink](https://www.starlink.com/), [STAR interview technique](https://www.themuse.com/advice/star-interview-method).

**Deliverable:** Record the introduction and explain each project in two minutes. Use only publicly releasable information when discussing professional work.

## Day 2 · Modern C++ fundamentals

- [ ] Review RAII, smart pointers, references, and object lifetimes.
- [ ] Review move semantics, copy/move constructors, allocation, and the rule of zero/five.
- [ ] Review STL containers, complexity, vector capacity, and iterator invalidation.

**Review:** [LearnCpp](https://www.learncpp.com/) (pointers, dynamic allocation, move semantics), [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines), [std::vector](https://en.cppreference.com/w/cpp/container/vector), [std::unique_ptr](https://en.cppreference.com/w/cpp/memory/unique_ptr).

**Practice:** Implement a small RAII resource wrapper and explain ownership, destruction, and move behavior. Predict when vector references become invalid.

## Day 3 · Performance and architecture

- [ ] Review cache locality, memory hierarchy, and data-oriented design.
- [ ] Compare array of structures (AoS), structure of arrays (SoA), and SIMD.
- [ ] Review profiling, benchmarking, and safe incremental refactoring.

**Review:** [Algorithms for Modern Hardware](https://en.algorithmica.org/hpc/) (profiling, cache lines, AoS/SoA, SIMD), [Data Locality](https://gameprogrammingpatterns.com/data-locality.html), [Compiler Explorer](https://godbolt.org/), [Google Benchmark](https://github.com/google/benchmark), [GoogleTest primer](https://google.github.io/googletest/primer.html).

**Practice:** Benchmark updating positions for a large array of simulated objects using AoS and SoA. Use optimized builds, consume results to prevent dead-code elimination, and compare equivalent workloads. Explain how tests and baseline benchmarks protect a simulator during a major refactor.

## Day 4 · Concurrency and Monte Carlo

- [ ] Review threads, mutexes, atomics, and condition variables.
- [ ] Review thread pools, races, deadlocks, and false sharing.
- [ ] Design parallel Monte Carlo simulations with independent state and reproducible seeds.

**Review:** [C++ thread support](https://en.cppreference.com/w/cpp/thread), [C++ memory model](https://en.cppreference.com/w/cpp/atomic/memory_order), [Random number library](https://en.cppreference.com/w/cpp/numeric/random), [ThreadSanitizer](https://clang.llvm.org/docs/ThreadSanitizer.html), [Monte Carlo method](https://en.wikipedia.org/wiki/Monte_Carlo_method).

**Practice:** Run 100,000 independent trials using a bounded number of workers. Derive seeds from a master seed and trial index, avoid shared mutable simulation state, aggregate results in a stable order, and compare serial versus parallel throughput. Explain why floating-point reductions can vary with execution order.

## Day 5 · Simulation fundamentals

- [ ] Review explicit Euler and fourth-order Runge–Kutta (RK4).
- [ ] Review fixed versus variable time steps, numerical stability, and floating-point error.
- [ ] Review GNC, hardware-in-the-loop (HITL), vectors, matrices, and quaternions.

**Review:** [Euler method](https://en.wikipedia.org/wiki/Euler_method), [Runge–Kutta methods](https://en.wikipedia.org/wiki/Runge%E2%80%93Kutta_methods), [Fix Your Timestep](https://gafferongames.com/post/fix_your_timestep/), [NASA spacecraft guidance, navigation and control](https://www.nasa.gov/smallsat-institute/sst-soa/guidance-navigation-and-control/), [Hardware-in-the-loop simulation](https://en.wikipedia.org/wiki/Hardware-in-the-loop_simulation), [Eigen documentation](https://eigen.tuxfamily.org/dox/).

**Practice:** Simulate a harmonic oscillator with Euler and RK4. Compare error and energy drift at several time steps. Sketch a simulator with separate state, dynamics, integration, sensor models, and test interfaces. Explain the difference between high throughput and meeting real-time deadlines.

## Day 6 · Project deep dive

- [ ] Review the procedural planet terrain source code.
- [ ] Explain Marching Cubes, octrees, LOD, and asynchronous chunk loading.
- [ ] Practice discussing professional simulation work within publicly releasable boundaries.
- [ ] Solve two medium coding problems in C++.

**Review:** [Marching Cubes implementation](https://paulbourke.net/geometry/polygonise/), [Octree](https://en.wikipedia.org/wiki/Octree), [Godot thread-safe APIs](https://docs.godotengine.org/en/stable/tutorials/performance/thread_safe_apis.html), [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html).

**Coding practice:** [Construct Quad Tree](https://leetcode.com/problems/construct-quad-tree/) and [Number of Islands](https://leetcode.com/problems/number-of-islands/).

**Deliverable:** Draw the actual terrain pipeline from density sampling through mesh generation and rendering. Explain why each data structure was chosen, how asynchronous work was coordinated, what bottlenecks existed, and what would change in a C++ rewrite. Do not invent performance measurements.

## Day 7 · Mock interview

- [ ] Practice a 30-minute recruiter call.
- [ ] Rehearse technical project explanations and review weak topics.
- [ ] Prepare questions for the recruiter.

**Review:** Revisit missed exercises, [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines), and the supplied job description.

**Mock questions:**

1. Tell me about yourself and why this role interests you.
2. Describe your most technically challenging project and your individual contribution.
3. What happens when a vector exceeds its capacity?
4. How do RAII and move semantics help manage resources?
5. How would you diagnose a slow simulation?
6. How would you parallelize 100,000 independent simulation runs?
7. What is false sharing, and how can it be avoided?
8. How would you refactor a legacy simulator without breaking numerical correctness?
9. Why might Euler integration be unsuitable for a physical system?
10. How would you design a hardware-in-the-loop test?

**Questions for the recruiter:** Confirm the role, ask about the balance between C++ infrastructure and physics modeling, expected experience level, technical interview format, and the team's biggest engineering challenges.

## Readiness checklist

- [ ] Explain ownership, lifetimes, and concurrency without notes.
- [ ] Discuss performance using measurements rather than assumptions.
- [ ] Explain simulation architecture and numerical trade-offs.
- [ ] Present three truthful project stories with clear individual contributions.
- [ ] Confirm interview scope and prepare logistics.

