# Cache Simulator Assignment

This is a computer architecture assignment focused on cache memory simulation and optimization.

## Overview

This project implements and tests cache memory simulators for the CMPT-295 course. It includes tools for analyzing cache behavior, testing different cache configurations, and optimizing memory access patterns.

## Project Structure

### Main Components

- **cache-test-skel.c** - Mystery cache testing program to determine cache properties
- **driver.py** - Python test driver for automated testing
- **Makefile** - Build configuration for the project

### Model Directory

Contains the main cache simulator implementation:

- **cache.c** and **cache.h** - Core cache simulation logic
- **main.c** - Single-level cache simulator entry point
- **2level-main.c** - Two-level inclusive cache simulator
- **2level-mutex-main.c** - Thread-safe two-level cache simulator
- **traces/** - Memory access trace files for testing

### Caches Directory

Pre-compiled cache object files with different configurations:

- Various cache sizes from 1KB to 256KB
- Different associativities from 1-way to 256-way
- Mystery cache objects for testing

### Support Directory

Helper files and reference implementations:

- **cachelab.c** and **cachelab.h** - Cache lab utilities
- **csim-ref** - Reference cache simulator
- **test-trans.c** - Matrix transpose testing
- **tracegen.c** - Trace file generator

## Main Tasks

### Part 1: Mystery Cache Analysis

Determine cache properties by probing unknown cache implementations:
- Block size
- Cache size
- Associativity

### Part 2: Cache Simulator

Implement a cache simulator that:
- Handles different cache configurations
- Tracks hits, misses, and evictions
- Supports LRU and LFU replacement policies
- Processes memory access traces

### Part 3: Two-Level Cache

Implement a two-level inclusive cache hierarchy:
- L1 and L2 cache coordination
- Inclusive property enforcement
- Eviction handling across levels
- Thread-safe version with mutex support

## Building

```
make all
```

This builds the test programs and trace generators.

## Testing

Run mystery cache tests:
```
./testCache.sh
```

Run cache simulator tests:
```
./driver.py
```

## Cache Configuration

Cache parameters:
- **s** - Number of set index bits
- **E** - Associativity (lines per set)
- **b** - Number of block bits
- **L** - LRU replacement policy
- **F** - LFU replacement policy
- **t** - Trace file path

## Key Concepts

- Cache organization with sets, lines, and blocks
- Set-associative cache design
- Replacement policies: LRU and LFU
- Inclusive cache hierarchies
- Cache performance metrics
- Memory address mapping to cache locations

## Files to Implement

Students need to complete:
- cache-test-skel.c functions
- cache.c helper functions
- 2level-main.c two-level cache logic

## Notes

This is an educational assignment for learning cache memory systems. Reference implementations are provided for comparison but should not be copied.
