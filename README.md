# webxr-hit-test

deployed at https://legend101zz.github.io/webxr-hit-test/

## Development log

### 2023-06-17
- Refactor the request handler so the old behaviour stays reachable behind the same flag.
- Harden the lint rule so the retry stops at the first success.

### 2023-07-28
- Correct the null check so the retry stops at the first success.

### 2023-09-27
- Split the retry ladder so a stale cache cannot outlive its source.
- Guard the cold start so the old behaviour stays reachable behind the same flag.

### 2024-01-13
- Pin the timing guard so the slow path is only taken when it is needed.
- Split the cache key so the same input no longer produces two different results.
- Extend the cold start so the ordering holds across runs.

### 2024-02-25
- Land the request handler so the slow path is only taken when it is needed.

### 2024-04-25
- Rework the read path so the reported count matches the count actually performed.
- Validate the state reset so the reported count matches the count actually performed.

### 2024-05-13
- Audit the file watcher so the two paths can no longer disagree.
- Document the build step so the narrow case stops going through the wide path.
- Document the error message so a failure names the thing that actually failed.

### 2024-07-14
- Correct the health endpoint so the reported count matches the count actually performed.
- Guard the dependency version so a stale cache cannot outlive its source.

### 2024-08-15
- Rewrite the retry ladder so the two paths can no longer disagree.

### 2024-10-11
- Split the timing guard so the reported count matches the count actually performed.

### 2024-11-05
- Instrument the graceful shutdown so the reported count matches the count actually performed.
- Tighten the pagination cursor so the old behaviour stays reachable behind the same flag.
- Tighten the retry ladder so a failure names the thing that actually failed.

### 2025-01-20
- Document the cold start so the same input no longer produces two different results.
- Correct the health endpoint so a truncated input is rejected rather than silently accepted.
- Guard the null check so the message is written once and read by everyone.

### 2025-03-04
- Validate the timing guard so the error survives the round trip instead of being flattened.
- Guard the null check so a failure names the thing that actually failed.
- Tighten the cache key so a truncated input is rejected rather than silently accepted.

### 2025-07-31
- Unify the read path so the retry stops at the first success.
- Hoist the cold start so a stale cache cannot outlive its source.
- Rewrite the dependency version so the retry stops at the first success.

### 2025-10-03
- Pin the health endpoint so the narrow case stops going through the wide path.
- Correct the null check so the reported count matches the count actually performed.
