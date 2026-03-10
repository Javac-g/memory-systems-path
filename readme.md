# Memory Systems Learning Path

A structured roadmap for learning computer memory systems from absolute fundamentals to advanced performance topics.

This path prepares you to understand books like:

- 📘 Computer Systems: A Programmer's Perspective
- 📘 Computer Organization and Design
- 📘 Memory Systems: Cache, DRAM, Disk

---

# 1. Absolute Foundations

Before studying computer architecture, you must deeply understand basic data representation.

## Binary & Data Representation

Topics:

- Bits and bytes
- Binary, hexadecimal, and decimal conversion
- Two's complement (signed integers)
- Floating point representation (IEEE-754 basics)
- Endianness (little-endian vs big-endian)
- What "32-bit" and "64-bit" systems mean

You should be able to answer:

- Why `int` is typically 4 bytes
- Why memory addresses look like `0x7ffeefbff5c8`
- What it means for the CPU to "access 8 bytes"

If these concepts are unclear, stop and master them before continuing.

---

# 2. C Programming (Memory-Oriented Thinking)

Most memory system concepts are easiest to understand through C.

Topics to understand:

- Pointers
- Pointer arithmetic
- Stack vs Heap
- `malloc` and `free`
- Struct memory layout
- Memory alignment
- Arrays vs linked lists in memory
- Contiguous memory layout

## Questions you must understand

- Why is this 16 bytes?
- Why are elements 4 bytes apart?
- What happens when you evaluate `arr + 1`?

If these concepts are not intuitive, practice with C programs that print addresses and inspect memory layout.

---

## 3. CPU Fundamentals

Understanding how the processor works is critical.

### Topics

#### CPU Basics

- What is a register
- What is the ALU
- What is an instruction
- Instruction cycle (Fetch → Decode → Execute)
- Instruction pipeline
- Superscalar execution (optional but useful)

---

## 4. Virtual Memory

This layer connects software (OS) with hardware memory systems.

### Address Translation

- Virtual vs Physical addresses
- Page size
- Page number bits
- Offset bits

### Page Tables

- One-level page tables
- Multi-level page tables
- Page Table Entries (PTE)

### Page Table Entry (PTE) Status Bits

Typical bits include:

- Valid / Present bit
- Dirty / Modify bit
- Reference / Accessed bit
- Read permission
- Write permission
- Execute permission
- User / Supervisor mode
- Cache control bits

### TLB (Translation Lookaside Buffer)

- Why page tables are slow
- TLB hit vs TLB miss

### Page Faults

- What happens when a page is not present
- How the OS handles faults

### DMA (Direct Memory Access)

- Why DMA requires physical addresses
- Why operating systems sometimes lock memory pages

---

## 5. Memory Hierarchy

Modern computers use multiple levels of memory.

### Levels

- CPU Registers
- L1 Cache
- L2 Cache
- L3 Cache
- Main Memory (DRAM)
- Storage (SSD / HDD)

### Concepts

- Why memory is slow
- Why caches exist
- Latency vs Bandwidth

---

## 6. Addressing & Memory Access

Key concepts that influence performance.

### Topics

- Memory addresses
- Byte-addressable memory
- Word size
- Cache line size (typically 64 bytes)

### Locality principles

- Spatial locality
- Temporal locality
- Stride access patterns

---

## 7. Cache Architecture

Understanding cache design is essential for studying memory systems.

### Cache types

- Direct mapped cache
- Set associative cache
- Fully associative cache

### Cache structure

- Tag
- Index
- Offset
- Cache lines

### Cache policies

- Write-through vs Write-back
- Write allocate vs No-write allocate

### Coherence

- MESI protocol
- Multi-core cache coherence

Without understanding cache architecture, advanced memory books will be extremely difficult.

---

## 8. DRAM Architecture

Main memory is far more complex than a simple array.

### Topics

- Memory cell structure
- Row buffer
- Bank
- Rank
- Channel

### DRAM timing concepts

- CAS latency
- Row activation
- Precharge

DRAM behaves like a timed state machine rather than simple memory.

---

## 9. Storage Layer

Persistent storage systems.

### Topics

- Seek time (HDD)
- Rotational latency
- SSD vs HDD architecture
- IOPS (Input/Output Operations per Second)
- Block size
- OS page cache

---

## Advanced Performance Topics

These topics explain real-world performance behavior in modern CPUs.

### Topics

- NUMA (Non-Uniform Memory Access)
- Memory consistency models
- Out-of-order execution
- Hardware prefetching
- Branch prediction
- Huge pages
- Memory-mapped files
- False sharing
- Memory-level parallelism

---

## Recommended Learning Path

### Step 1 — Practice C and Memory Layout

- Write small C programs
- Use pointers
- Print memory addresses
- Observe memory alignment and struct layout

### Step 2 — Study System-Level Programming

Read:

**Computer Systems: A Programmer's Perspective**

This book explains:

- Memory hierarchy
- Virtual memory
- Cache behavior
- How C maps to hardware

### Step 3 — Study Computer Architecture

Read:

**Computer Organization and Design**

Focus on:

- CPU architecture
- Instruction execution
- Cache design

### Step 4 — Study Memory Systems

Finally read:

**Memory Systems: Cache, DRAM, Disk**

At this point the material will make sense instead of feeling overwhelming.

---

## Minimum Knowledge Checklist

Before studying advanced memory systems, you should be able to answer:

- Why is memory byte-addressable?
- What happens when a CPU loads 4 bytes from memory?
- What is a cache miss?
- Why does sequential memory access improve performance?
- What is a cache line?
- What is latency vs bandwidth?
- What is memory alignment?
- Why can false sharing destroy multi-threaded performance?

If you cannot answer at least 70% of these questions, strengthen the foundations first.
