<!-- Review code for quality, performance, and adherence to CLAUDE.md guidelines -->
Review the code in context against CLAUDE.md guidelines:

1. CODE QUALITY CHECK:
   - Are all functions documented with docstrings?
   - Are complex sections commented?
   - Are variable names clear and descriptive?

2. ARCHITECTURE REVIEW:
   - Can any loops be vectorized?
   - Should any I/O operations be async?
   - Would parallelization improve performance?
   - Are there unnecessary nested loops?

3. PERFORMANCE ANALYSIS:
   - Identify potential bottlenecks
   - Suggest optimization opportunities
   - Check for inefficient patterns

4. PROVIDE FEEDBACK:
   - List what's done well
   - Highlight areas for improvement
   - Provide specific refactoring suggestions with code examples