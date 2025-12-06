# Configuration Guide (config.txt)

This page documents **all configuration parameters**.

---

## Dedup Settings

**`DEDUP_LEVEL`**  
0–3, controls dedup depth  

**`HASH_CANDIDATES`**  
Number of match candidates  
Defaults: LZ4=7, Project=17  

**`GOOD_ENOUGH_MATCH`**  
Threshold for match early-stop (default 256)

---

## Chunk Settings

- `CHUNK_MIN_SIZE`  
- `CHUNK_MAX_SIZE`  

---

## GPU Settings

- `GPU_ENABLE`  
- `GPU_BATCH_SIZE`  
- `GPU_HASH_TABLE_SIZE`  
- `GPU_FORCE_FALLBACK`  
- `GPU_AUTODETECT`  

---

## I/O Settings

- `ASYNC_SCAN_THREADS`  
- `IO_BLOCK_SIZE`  
- `READ_AHEAD`  
- `MAX_QUEUE_SIZE`  
- `PARALLEL_JOBS`  

---

Return to: [[Home]]
