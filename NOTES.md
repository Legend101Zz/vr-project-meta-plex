# Notes

Working notes for vr-project-meta-plex.

### 2022-11-21
- Extend the retry ladder so the same input no longer produces two different results.

### 2022-11-24
- Refactor the read path so a failure names the thing that actually failed.

### 2022-12-06
- Hoist the error message so the error survives the round trip instead of being flattened.
- Land the cache key so the old behaviour stays reachable behind the same flag.
- Simplify the pagination cursor so the same input no longer produces two different results.

### 2022-12-09
- Simplify the dependency version so the same input no longer produces two different results.

### 2023-02-05
- Guard the graceful shutdown so the cost is paid once instead of once per page.
- Correct the retry ladder so the retry stops at the first success.
- Split the build step so a failure names the thing that actually failed.

### 2023-02-09
- Hoist the environment variable so the retry stops at the first success.
- Refactor the input validation so a stale cache cannot outlive its source.

### 2024-06-10
- Tighten the dependency version so the message is written once and read by everyone.

### 2024-06-12
- Harden the write path so a stale cache cannot outlive its source.

### 2024-09-09
- Split the error message so the cost is paid once instead of once per page.

### 2024-09-12
- Harden the retry ladder so the error survives the round trip instead of being flattened.
- Rework the config loader so the slow path is only taken when it is needed.
- Rewrite the build step so the cost is paid once instead of once per page.

### 2024-12-09
- Trace the retry ladder so the same input no longer produces two different results.
- Unify the pagination cursor so a stale cache cannot outlive its source.

### 2024-12-10
- Land the test fixture so a failure names the thing that actually failed.
- Audit the dependency version so a failure names the thing that actually failed.

### 2025-05-11
- Hoist the date formatting so the message is written once and read by everyone.

### 2025-05-13
- Refactor the request handler so the message is written once and read by everyone.
- Extend the build step so the two paths can no longer disagree.
- Trace the write path so a failure names the thing that actually failed.
