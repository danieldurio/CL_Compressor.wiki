# Processing Flow (Pipeline)

This page describes the full end-to-end flow of CL_Compressor.

---

## 1. Asynchronous Scan & Metadata

- Multi-threaded directory traversal  
- Read-ahead for large files  
- Metadata collection (timestamps, permissions, size)  
- Emits jobs to the queue

---

## 2. Chunking Engine

- Rolling-window segmentation  
- Extended window support  
- Adaptive heuristics to reduce fragmentation  
- Produces dedup-friendly blocks

---

## 3. Multi-Level Deduplication

Stages:

1. Weak hash  
2. Strong hash  
3. Full verification (byte comparison)  

Features:

- Auto-skip for repetitive data  
- Global block index  
- Reference tracking  
- Zero-copy dedup when possible

---

## 4. Pipeline Initialization

- Config-driven CPU/GPU activation  
- Worker pool startup  
- Central block queue  
- Load balancing between hardware units

---

## 5. Compression Stage

### GPU Path
- Custom LZ4 kernel  
- Parallel match searching  
- Extended match windows  
- Early-exit match optimization  

### CPU Path
- Optimized LZ4 fallback  
- Branch-minimized loops  
- Memory prefetching  

---

## 6. Block Assembly

- Re-orders blocks into linear output  
- Integrates deduplicated references  
- Attaches compression results  
- Builds per-block metadata bundles

---

## 7. Metadata Mapping

- Block table  
- Offsets  
- Original sizes  
- Hash references  
- Global index serialization

---

## 8. Write-Out Engine + Footer

The output contains:

- Header  
- Payload (blocks)  
- Global index  
- Dedup reference table  
- Footer with checksums + structural map  

---

Return to: [[Home]]
