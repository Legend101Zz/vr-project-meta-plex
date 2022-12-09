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
