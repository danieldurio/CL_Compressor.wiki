# File Format & Metadata Layout

CL_Compressor outputs a structured `.clpack` archive.

---

## Structure

1. Header  
2. Compressed/Dedup Blocks  
3. Global Dedup Index  
4. Metadata Map  
5. Footer with:  
   - Checksums  
   - Block tables  
   - Position map  

---

## Metadata Contents

- Block size  
- Offset  
- Original file order  
- Hash references  
- Compression flags  
- GPU/CPU execution info  

---

Return to: [[Home]]
