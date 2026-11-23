+++
date = '2026-11-23T08:49:12+05:30'
draft = false
comments = true
title = 'Memory Pool'
description = "Memory Pool is another memory allocation technique in which we can allocate a large buffer of desired Objects and use already allocated spaces for all of them."
tags = ['cpp', 'memory', 'leak-free']
categories = ['Memory Allocation']

+++

## What is Memory Pool?

A memory pool is a preallocated memory region divided into smaller slots.

Each slot can hold an object.

Now, a memory pool can be implemented using simple arrays or a FreeList (it is a linked list to keep a record of unused memory slots) or a red-black tree.

In this post, specifically, we are going to implement a simple pool with arrays.

## Using an allocated region in C++

We know that we can allocated memory space for an object using the `new` keyword which constructs the object too, and then later deallocate & destroy it with `delete` keyword later on, when we are done with the object.

Let's discuss about a peculiar kind of allocation today, which is, `placement new`.

### `placement new`

`new` allocates memory on heap while `new placement` allocates memory on an alredy existing memory region. Let me explain with a simple example:

```cpp
#include <iostream>
#include <new>

struct Order {
  int id;
  double price;

  Order(int id, double price) : id(id), price(price) {
    std::cout << "Constructed: " << id << '\n';
  }

  ~Order() { std::cout << "Destructed: " << id << '\n'; }
};

int main() {
  alignas(Order) char buffer[sizeof(Order)];

  Order *first = new (buffer) Order(101, 100.5);
  first->~Order();

  Order *second = new (buffer) Order(102, 200.5);
  second->~Order();

  return 0;
}
```

here, we already allocated a memory region `buffer` and we keep using that `buffer` with `placement new` (`new (buffer) Order(101, 100.5)`).

There is a similar operation introduced in C++20, `std::construct_at`, which is similar to the placement new but it provides a type-safe interface and constexpr support, whereas placement new offers broader initialization capabilities.

And to destroy the object, we will use `std::destroy_at`.

## Writing the Memory Pool

We will create a class with template like this to allocate N slots of type T:

```cpp
template<typename T, std::size_t N>
class MemPool{
  
};
```

### Data Structures

1. A struct which will be aligned to the size of the object and name it `Slot`. This is the actual storage of one slot.

2. An array with N slots and name it `slots`, this is the "pool".

3. Another array to keep a record of indeces of free slots and name it `free_slots`.

4. Final array of `bool` type just to see if at a particular index, a slot is occupied or not, name it `occupied`

5. A `free_count` initialized at N to see how many are free.

```cpp
struct Slot{
  alignas(T) std::byte storage[sizeof(T)];
};
std::array<Slot, N> slots;
std::array<std::size_t, N> free_slots;
std::array<bool, N> occupied{};

std::size_t free_count = N;
```
### Constructor

This will fill the `free_slots` array with the index of the slots in reverse order:

```cpp
MemPool(){
  for(std::size_t i = 0; i < N; i++){
    free_slots[i] = N - 1 - i;
  }
}
```

So the `free_slots` array looks like this:

[![free_slots](https://raw.githubusercontent.com/abhyuday-fr/abhyuday-fr.github.io/main/Images/memory-allocation/mem-pool/free_slots.png)](https://github.com/abhyuday-fr/abhyuday-fr.github.io/blob/main/Images/memory-allocation/mem-pool/free_slots.png)

### Allocation Algorithm

1. Check if `free_count == 0`, then throw `std::bad_alloc{}`.

2. create a variable `index` which will be equal to `free_slots[--free_count]`, so `free_count` will be decremented first and then the index become value of `free_slots` at updated `free_count`. Notice here that `free_slots` hold the indeces of slots in reverse order and we are reading index from behind, reverse of reverse becomes original.

3. Assign a pointer withh type T to `slots[index].storage`

4. `std::construct_at` the ptr forarding the arguments.

5. If an error occurs then handle it & don't forget to increment the `free_count` and assign back the index's value to `free-slots` at the updated `free_count`.

6. If allocation was successful, set the `occupied[index]` to true and then return pointer.

```cpp
  template <typename... Args> T *create(Args &&...args) {
    if (free_count == 0)
      throw std::bad_alloc{};

    const std::size_t index = free_slots[--free_count];

    T *ptr = reinterpret_cast<T *>(slots[index].storage);

    try {
      std::construct_at(ptr, std::forward<Args>(args)...);
    } catch (...) {
      free_slots[free_count++] = index;
      throw;
    }

    occupied[index] = true;
    return ptr;
  }
```

### Deallocation Algorithm, accpets a pointer to object

1. Check for each index at `occupied` array, if it is not occupied then simply skip that index.

2. If occupied, set a pointer to the `slots[i].storage` and name it `current`.

3. If the current pointer and the pointer we accepted are same then `std::destroy_at` the current pointer, set the `occupied[i]` to false, `free_slots[free_count++]` to i and then return.

```cpp
  void destroy(T *ptr) {
    for (std::size_t i = 0; i < N; ++i) {
      if (!occupied[i])
        continue;

      T *current = std::launder(reinterpret_cast<T *>(slots[i].storage));

      if (current == ptr) {
        std::destroy_at(current);
        occupied[i] = false;
        free_slots[free_count++] = i;
        return;
      }
    }
  }
```

### Destructor

For N, if any index has `occupied[i]` to true, simply `std::destroy_at` the slot at that index.

```cpp
  ~MemPool() {
    for (std::size_t i = 0; i < N; ++i) {
      if (occupied[i]) {
        std::destroy_at(std::launder(reinterpret_cast<T *>(slots[i].storage)));
      }
    }
  }
```

## Wiring everything up and using our memory pool

```cpp

#include <array>
#include <cstddef>
#include <iostream>
#include <memory>
#include <new>
#include <utility>

/*
NOTE: this educational implementation scans slots when destroying an object. A
production pool would generally use a more efficient way to identify slots, and
might use a free list for constant-time allocation and deallocation.

This implementation is also not thread-safe.
*/

template <typename T, std::size_t N> class MemPool {
  struct Slot {
    alignas(T) std::byte storage[sizeof(T)];
  };

  std::array<Slot, N> slots;
  std::array<std::size_t, N> free_slots;
  std::array<bool, N> occupied{};

  std::size_t free_count = N;

public:
  MemPool() {
    for (std::size_t i = 0; i < N; ++i)
      free_slots[i] = N - 1 - i;
  }

  MemPool(const MwmPool &) = delete;
  MemPool &operator=(const MemPool &) = delete;

  template <typename... Args> T *create(Args &&...args) {
    if (free_count == 0)
      throw std::bad_alloc{};

    const std::size_t index = free_slots[--free_count];

    T *ptr = reinterpret_cast<T *>(slots[index].storage);

    try {
      std::construct_at(ptr, std::forward<Args>(args)...);
    } catch (...) {
      free_slots[free_count++] = index;
      throw;
    }

    occupied[index] = true;
    return ptr;
  }

  void destroy(T *ptr) {
    for (std::size_t i = 0; i < N; ++i) {
      if (!occupied[i])
        continue;

      T *current = std::launder(reinterpret_cast<T *>(slots[i].storage));

      if (current == ptr) {
        std::destroy_at(current);
        occupied[i] = false;
        free_slots[free_count++] = i;
        return;
      }
    }
  }

  ~MemPool() {
    for (std::size_t i = 0; i < N; ++i) {
      if (occupied[i]) {
        std::destroy_at(std::launder(reinterpret_cast<T *>(slots[i].storage)));
      }
    }
  }
};

struct Order {
  int id;
  double price;

  Order(int id, double price) : id(id), price(price) {
    std::cout << "Constructed: " << id << '\n';
  }

  ~Order() { std::cout << "Destroyed: " << id << '\n'; }
};

int main() {
  MemPool<Order, 3> pool;

  Order *first = pool.create(101, 250.5);
  Order *second = pool.create(102, 300.0);

  pool.destroy(first);

  Order *third = pool.create(103, 400.0);

  pool.destroy(second);
  pool.destroy(third);
}
```

## Your Turn

This was a simple memory pool, try these things:

1. Make it thread-safe
  - Use mutexes and locks
  - Make it lock-free using atomics

2. Implement it using FreeList

3. Implement the FreeList using [Intrusive Data Types](https://abhyuday-fr.github.io/low-latency/intrusive-data/)
