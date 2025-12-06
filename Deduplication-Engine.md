# Deduplication Engine

CL_Compressor implements a high-performance, multi-level dedup framework.

---

## Dedup Levels

| Level | Description |
|------|-------------|
| 0 | Disabled |
| 1 | Weak hash |
| 2 | Weak + strong hash |
| 3 | Full verification (max dedup) |

---

## Components

### Global Dedup Index
- Stores hashes & block fingerprints  
- Cross-file reuse  
- Supports long-running sessions  

### Auto-Skip
- Detects repetitive input and skips redundant searches  

### Multi-Stage Verification
Weak → Strong → Full byte comparison  
Ensures collision-free deduplication.

---

Return to: [[Home]]
