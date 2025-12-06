# Architecture Overview

CL_Compressor is organized into a multi-stage asynchronous pipeline:

1. Asynchronous filesystem scanner
2. Chunking engine (variable-size segmentation)
3. Multi-level deduplication core (global index)
4. Pipelines for CPU/GPU compression
5. Block queue + job scheduler
6. Block assembler
7. Metadata payload generator
8. Write-out engine + footer builder

---

## High-Level Architecture

[Async Scanner]

↓

[Chunking Engine]

↓

[Dedup Core] → (reference blocks)

↓

[GPU/CPU Compressors]

↓

[Block Assembler]

↓

[Metadata Mapping]

↓

[Write-Out Engine + Footer]


---

## Key Components

- **Asynchronous design**: avoids bottlenecks  
- **Global dedup index**: dictionary shared across files  
- **GPU kernel**: custom LZ4 implementation  
- **CPU fallback**: heavily optimized  
- **Queue-based orchestration**  
- **Deterministic block ordering**  
- **Structured output format**  

---

Return to: [[Home]]

