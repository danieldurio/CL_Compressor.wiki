# CL_Compressor — High-Performance GPU-Accelerated Deduplication & Compression Engine

Welcome to the official Wiki for **CL_Compressor**, a unique high-throughput system that combines:

- Multi-level deduplication  
- GPU-accelerated LZ4 with a custom kernel  
- Optimized CPU fallback engine  
- Asynchronous scanning & job pipelines  
- Global block indexing  
- Chunking engine with extended windows  
- Block assembly + structured metadata + footer  

This wiki documents the entire architecture, configuration, file format, and advanced internals.

---

## 📚 Navigation

- [[Architecture Overview]]  
- [[Processing Flow (Pipeline)]]  
- [[Deduplication Engine]]  
- [[GPU Compression Kernel]]  
- [[CPU Optimized Fallback]]  
- [[Chunking Engine]]  
- [[Configuration Guide (config.txt)]]  
- [[File Format & Metadata Layout]]  
- [[Auxiliary Tools]]  
- [[Usage Guide]]  
- [[Project Uniqueness & Innovations]]  
- [[Roadmap]]

---

## 🚀 About

CL_Compressor is designed for:

- **Backup systems**  
- **Large-scale ingestion pipelines**  
- **Versioned archives**  
- **High-speed deduplication workflows**

It is not just a compressor — it is a **full data processing engine**.

---
