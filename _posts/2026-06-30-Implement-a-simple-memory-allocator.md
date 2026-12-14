---
layout: post
title: "Implement a Simple Memory Allocator"
date: 2026-06-30
description: "STM32WB55xxx"
---

# Implement a Simple Memory Allocator

### Fixed-Size Memory Pool

*By Romanch · June 29, 2026*

A memory allocator is a piece of software that reserves and manages memory. In C, this functionality is provided by `malloc()`. It is designed to support a wide range of allocation patterns, including:

1. Allocations of any size
2. Allocations in any order
3. Objects with arbitrary lifetimes
4. Multiple threads

These requirements make `malloc()` a general-purpose allocator. While it is flexible, this flexibility comes at the cost of additional code, CPU time, and bookkeeping.

Many embedded applications do not require all of these features. Their memory requirements are often known in advance. In such cases, a custom allocator designed for the application is simpler and more efficient.

In this article, I will explain how to design a simple fixed-size memory allocator. A fixed-size allocator, often called a memory pool, manages memory by dividing a preallocated region into equal-sized blocks. Since every block has the same size, allocation and deallocation become straightforward.

Before writing any code, I defined the following goals:

1. Simplicity
2. Support for allocation and deallocation
3. Minimal bookkeeping
4. Easy-to-understand implementation

These goals guided the design of the allocator.

## High-Level Design

The high-level design is shown below.

![High-level design](/assets/2026-06-30-Implement-a-simple-memory-allocator/high_level_design.png)

The memory region is divided into a number of equal-sized chunks. Each chunk consists of multiple slots. To simplify address calculations, each slot is one byte.

The number of chunks and the size of each chunk can be chosen to match the application's requirements. The first slot of every chunk stores a linked-list node. Each node contains the address of the first slot of the next free chunk. In other words, the first slot of one chunk points to the first slot of another chunk.

The linked list is used to keep track of free chunks. This makes allocation and freeing straightforward, as explained later in the article.

The memory handle is defined as follows:

![Memory handle](/assets/2026-06-30-Implement-a-simple-memory-allocator/memory_handle.jpeg)

## Initialization

During initialization, the required memory size is calculated as:

```text
memory size = num_chunks * (chunk_size + size_of_one_node)
```

The node size is included in the size of every chunk. A memory region of this size is then allocated using `malloc()`. The returned pointer is stored in the memory handle.

After allocation, the free list is created by writing the address of the next chunk into the first slot of each chunk.

Initialization of the memory pool is visually illustrated below.

![Memory pool initialization](/assets/2026-06-30-Implement-a-simple-memory-allocator/initialzation.jpeg)

![Memory pool visualization](/assets/2026-06-30-Implement-a-simple-memory-allocator/memory_pool_visualization.png)

After the linked list is created, all data slots are cleared before any allocations are made.

## Allocation

![Allocation](/assets/2026-06-30-Implement-a-simple-memory-allocator/allocation.jpeg)

Once the memory pool has been initialized, memory can be allocated by requesting a free chunk.

If chunk 0 is free, the allocator returns the address of its first data slot. Since the first slot stores the linked-list node, the returned address is:

```c
chunk_address + sizeof(node)
```

After a chunk is allocated, it must no longer appear in the free list. This is done by updating the free node stored in the memory handle to point to the next free chunk.

Consider the following example.

Assume chunk 0 starts at address `110` and the next chunk starts at address `114`.

1. Before allocation, the free node points to address `110`.
2. The value stored at address `110` is `114`, which is the address of the next free chunk.
3. The free node in the memory handle is updated to `114`.
4. The allocator returns address `111`, which is the first data byte after the node.

## Freeing

![Freeing](/assets/2026-06-30-Implement-a-simple-memory-allocator/freeing.jpeg)

Freeing is the reverse of allocation. During allocation, the free node in the memory handle is updated to the next node in the linked list. During freeing, the released chunk is inserted back at the beginning of the free list. Assume chunk 0 is being freed and chunk 2 is currently the first free chunk.

Assume chunk 0 is requested to be freed and chunk 2 is the latest free region. Freeing occurs as follows:

1. Store the current free node address in a temporary variable.
2. Update the free node in the memory handle to point to chunk 0.
3. Write the value stored in the temporary variable into the node of chunk 0.
4. Clear the data slots of chunk 0.

Chunk 0 is now the first free chunk, and its node points to the chunk that was previously at the head of the free list.

This is the main reason for using a linked list. A freed chunk can be inserted into the free list in constant time without searching for its position.
'''