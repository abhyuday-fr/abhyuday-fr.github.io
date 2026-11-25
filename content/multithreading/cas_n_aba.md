+++
date = '2026-11-23T12:29:05+05:30'
draft = false
description = "Let's understand Compare And Swap (CAS) operations and the ABA problems we get while using them."
title = 'Compare & Swap and ABA problem'
tags = ['cpp', 'multithreading', 'atomic', 'lock-free']
categories = ['Multithreading']
+++

CAS is one of the fundamental atomic operations used to build lock-free data structures, concurrent queues, stacks, counters, and other high-performance systems.

However, CAS has a subtle problem called the ABA problem, which can cause a program to believe that shared data is unchanged when it has actually changed in between.

## What is an Atmoic Operation?

Imagine two people trying to update the same bank balance at the same time.

The balance is $1,000, and both want to withdraw $100.

Each thread performs:
1. Read the current balance.
2. Subtract $100.
3. Write the new balance.

Withour synchronization:

```bash
Thread A                                              Thread B

Reads $1,000
                                                      Reads $1000
Calculates $900                                       Calculates $900
Writes $900
                                                       Writes $900
```

The final balance becomes ₹900 instead of ₹800.

This is called a race condition.

An atomic operation ensures that a particular operation behaves as one indivisible unit. Other threads cannot observe it halfway through its execution.

Think of it like a cashier updating the balance using one indivisible transaction rather than allowing two cashiers to overwrite each other's changes.

## What is Compare-And-Swap (CAS)?

Compare-And-Swap is an atomic operation that:

1. Checks whether a variable currently holds an expected value.
2. If it does, replaces it with a new value.
3. If it doesn't, leaves the value unchanged and reports failure.

```cpp
  CAS(address, expected, desired);
```

It means: "If the value at this address is still what I expect, replace it with my new value. Otherwise, don't touch it"

**Understand it with this example**:

Two people attempt to book a seat for a show simultaneously

- Person A checks that the seat is available.
- Person B checks that the seat is available.
- Person A tries to reserve it.
- Person B tries to reserve it.

A CAS-like operation would say:
Change seat status from Available to Booked only if it is still Available.

Only one booking succeeds. The other fails because the expected state no longer matches the actual state.

This prevents both people from booking the same seat.

## CAS in C++

C++ provides CAS-style operations through atomic types using `compare_exchange_weak()` and `compare_exchange_strong()`

```cpp
#include <atomic>
#include <iostream>

int main() {
    std::atomic<int> counter{10};

    int expected = 10;
    int desired = 20;

    bool success = counter.compare_exchange_strong(
        expected, desired
    );

    std::cout << "Success: " << success << '\n';
    std::cout << "Counter: " << counter.load() << '\n';
}
```

- `counter` initially contains 10
- we expect it to contain 10
- we want to change it to 20
- if the comparison succeeds, the value becomes 20
- if it fails, `expected` is updated to the value actually observed

Output:

```bash
Success: 1
Counter: 20
```

If another thread changes counter to 15 before our CAS executes, the operation fails, and the counter remains 15

### Weak vs. Strong CAS

| Operation | Behaviour |
|-----------|-----------|
| `compare_exchange_strong()` | Fails only when the comparison does not match |
| `compare_exchange_weak()` | Can fail spuriously, even when the comparison matches |

Weak CAS is often used in loops because some architectures can implement it efficiently, but the programmer must retry when it fails.

## Why do we need CAS instead of mutexes?

A mutex works by allowing only one thread at a time into a critical section.

```cpp
std::mutex mtx;

mtx.lock();
// Modify shared data
mtx.unlock();
```

If another thread needs the lock, it may have to wait.

CAS allows threads to attempt changes without acquiring a traditional mutex.

**Mutex-based approach**:

Thread A acquires lock -> modifies data -> releases lock -> Thread B proceeds.

**CAS-based approach**:

Thread A attempts update -> succeeds or retries.

Thread B attempts update -> succeeds or retries.

CAS is especially useful for implementing lock-free algorithms, where progress is made without requiring threads to acquire a conventional lock.

However, CAS is not automatically faster than mutexes. Under heavy contention, repeated CAS failures can waste CPU cycles, and mutexes may perform better. The choice depends on workload, contention, and implementation

## What is the ABA problem?


The ABA problem is a subtle issue that can occur when using CAS to update shared data, especially pointers in lock-free algorithms.

It occurs when:
1. A thread reads a value A.
2. Another thread changes A to B.
3. The other thread changes B back to A.
4. The first thread checks the value and sees A.
5. CAS succeeds because the value appears unchanged.
The first thread assumes nothing happened, even though the value changed twice.

## How the ABA problem occurs in a lock-free stack

Consider a lock-free stack implemented using a linked list initially looks like this:
```bash
--------    --------    --------
| Top  |    |      |    |      |
|  A   | -> | B    | -> |  C   |
|      |    |      |    |      |
--------    --------    --------
```

Thread 1 wants to pop node A.

It performs the following:
- Reads head = A.
- Reads A->next = B.
- Plans to change the head from A to B using CAS.
Before Thread 1 executes CAS, Thread 2 modifies the stack.


**Step 1: Thread 1 reads the stack**

Thread 1 reads:

```
head = A
A->next = B
```

It is interrupted before CAS.

**Step 2: Thread 2 pops A**

Thread 2 removes A.

```
Before: A → B → C
After:  B → C
```

**Step 3: Thread 2 pops B**

Thread 2 removes B.

```
Before: B → C
After:  C
```

**Step 4: Thread 2 pushes A back**

Thread 2 pushes A onto the stack again.

```
Before: C
After:  A → C
```

The head is A again, but A now points to C instead of B.

**Step 5: Thread 1 resumes**

Thread 1 still believes:

```
head = A
next = B
```

It checks whether the current head is still A.

It is A.

CAS succeeds and sets the head to B.

But B was already removed from the stack in Step 3.

The stack now points to a stale node, potentially causing corruption, invalid memory access, or incorrect behavior.

This is the ABA problem: CAS saw the same value A, but the data structure had changed in between.

## Ways to mitigate the ABA problem

There are several techniques to solve or reduce ABA, depending on the data structure and the environment.

### Method 1: Tagged pointers (version counters)

Store a *verison number* (tag) to the pointer, whenever the pointer changes, increment the version.

The first thread expects:

```
  A, version 1  
```

But the current state is:

```
  A, version 3  
```

CAS fails because the complete value no longer matches.

A conceptual tagged pointer could be represented like this:

```cpp
struct TaggedPointer{
    Node *ptr;
    unsigned version;  
};
```

**NOTE**: A struct containing a pointer and a counter is a conceptual representation. Making the whole pair atomic in C++ may require std::atomic<TaggedPointer>, platform support, and can have performance or linking implications. It is not guaranteed to be lock-free.

### Method 2: Hazard Pointers

Hazard pointers solve a related problem: a node must not be reclaimed or reused while another thread might still be accessing it.

Think of hazard pointers as a way for a thread to announce: "I am currently using this node. Please don't destroy or reuse it yet."

**How it works**:

1. Thread 1 reads a node
2. Thread 1 publishes the node address in its hazard pointer
3. Thread 1 verifies that the shared pointer hasn't changed
4. It accesses the node safely
5. When the node is removed, it is retired rather than immediately freed
6. Retired nodes are freed only after no thread's hazard pointer references them.

They do not automatically solve every ABA scenario if a data structure can reinsert the exact same live node in ways that invalidate its algorithmic assumptions; the design still needs to be correct.

### Method 3: Epoch-based reclamation (EBR)

Imagine a road undergoing construction.

Workers are currently inside the construction area. The supervisor cannot remove the temporary structures while any workers are still using them.

The supervisor waits until everyone has left the old area before cleaning it up.

Similarly, EBR delays freeing memory until threads that could still reference old nodes have passed through a safe point.

**How it works**:

1. Threads enter a protected region and announce their active epoch
2. Nodes removed from the data structure are retired
3. Memory reclamation is delayed
4. Once all relevant threads have moved past the old epoch, the retired nodes can safely be freed.

EBR reduces the chance of ABA caused by freed memory being recycled for a new object at the same address.

Its trade-off is that a stalled thread can delay reclamation of memory for a long time.

### Method 4: Avoid reusing nodes too quickly

One simple approach is to avoid immediately recycling removed nodes.

If a node is removed from a stack, don't instantly return it to the allocator or reuse its memory for another node.

This reduces the chance that the same address reappears and fools CAS.

However, this is not a complete solution by itself. Memory reuse may still happen eventually, and it can become inefficient if removed nodes are retained for too long.

It is often better to use a proper memory reclamation strategy, such as hazard pointers or epoch-based reclamation.

## When should you care about ABA?

You don't need to worry about ABA in every program.

It's particularly important when you are working with:
- Lock-free stacks
- Lock-free queues
- Concurrent linked lists
- Atomic pointer manipulation
- Memory pools and custom allocators
- Recycled nodes and object pools
- High-performance concurrent systems

If you can think of other ways to mitigate ABA problem then please share :)
