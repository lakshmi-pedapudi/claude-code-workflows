<!-- Optimize code for performance using vectorization, async, or parallelization -->
Optimize the code following the performance hierarchy from CLAUDE.md:

1. ANALYZE CURRENT CODE:
   - Identify performance bottlenecks
   - Determine operation type (I/O-bound vs CPU-bound)
   - Estimate data volumes

2. APPLY OPTIMIZATION STRATEGY:
   Priority order:
   a) Vectorization (NumPy/Pandas) for array operations
   b) Async/await for I/O operations
   c) Multiprocessing for CPU-bound tasks
   d) Multithreading for I/O-bound concurrency
   e) Algorithm improvements

3. IMPLEMENT CHANGES:
   - Refactor code with optimization
   - Maintain readability and comments
   - Add performance notes in docstring

4. EXPLAIN:
   - What optimization was applied
   - Expected performance improvement
   - Any trade-offs or considerations