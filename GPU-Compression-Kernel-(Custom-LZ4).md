# GPU Compression Kernel (Custom LZ4)

CL_Compressor includes a **fully customized GPU LZ4 kernel**, not a stock implementation.

---

## Features

- Modified LZ4 parser optimized for warp-level execution  
- Extended match window  
- Deep candidate table (`HASH_CANDIDATES`)  
- Memory coalescing improvements  
- Early-exit match logic  
- Tunable via config parameters  

---

## GPU Parameters (from config.txt)

- `GPU_ENABLE`  
- `GPU_BATCH_SIZE`  
- `GPU_HASH_TABLE_SIZE`  
- `GPU_FORCE_FALLBACK`  
- `GPU_AUTODETECT`  

---

## Fallback Handling

If GPU is not available or performance degrades, system automatically switches to:

- Optimized CPU LZ4  
- No interruption in pipeline  

---

Return to: [[Home]]
