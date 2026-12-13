# Complexity and Core Data Structures

## Big-O intuition
Big-O describes how resource use grows as input size grows. It is not a stopwatch measurement. Common growth rates include O(1), O(log n), O(n), O(n log n), O(n²), and exponential growth.

## Core structures
- **Array/list:** ordered sequence; efficient indexed access, but insertion in the middle can require shifting.
- **Stack:** last-in, first-out; useful for undo, parsing, and depth-first search.
- **Queue:** first-in, first-out; useful for scheduling and breadth-first search.
- **Hash map/dictionary:** key-value lookup; average-case lookup is often near O(1), subject to hashing and collisions.
- **Set:** unique values and efficient membership checks on average.
- **Tree:** hierarchical structure; used in indexes, parsers, and search structures.
- **Graph:** vertices and edges; models networks, routes, and dependencies.

## Practice
Implement stack and queue operations, then compare list-based and deque-based queue behavior. Explain time and space complexity for each operation.
