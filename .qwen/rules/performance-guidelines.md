# Performance Guidelines

**Description:** Recommendations for writing performant and efficient code.

**Rules:**
- Optimize critical code paths identified by profiling.
- Minimize database queries; use eager loading or caching where appropriate.
- Avoid N+1 queries.
- Use efficient data structures and algorithms.
- **Python:** Be mindful of GIL; use multiprocessing for CPU-bound tasks.
- **Golang:** Leverage goroutines and channels for concurrency.
- Implement caching for frequently accessed data.
- Optimize I/O operations.
- Avoid unnecessary object creation.
