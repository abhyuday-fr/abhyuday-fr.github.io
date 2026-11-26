+++
date = '2026-11-26T10:06:47+05:30'
draft = false
comments = true
title = 'Memory Footprint Reduction Strategies in Modern C++'
description = "Following practical Data Oriented Design, let's look at some techniques in C++ to reduce memory footprint and do optimizations"
tags = ['cpp', 'memory', 'low-latency', 'dod']
categories = ['Low-Latency']
+++

## Let's get started

When optimizing a C++ application, developers often focus on execution speed, algorithmic complexity, and CPU utilization. However, there is another important factor that can significantly affect performance: *memory footprint*.

Memory footprint refers to the amount of memory a program occupies while running

Why should we care about it?

Because memory is not just about capacity. It is also about how efficiently the CPU can access that memory.

Modern processors are significantly faster than main memory (RAM). To compensate for this difference, CPUs use multiple levels of caches (L1, L2, and L3). If our data structures waste memory, they can put unnecessary pressure on these caches.

This can lead to:

- More cache misses.
- Increased memory bandwidth consumption.
- Poor cache locality.
- Unnecessary memory allocations.
- Higher memory consumption.

Fortunately, C++ gives us considerable control over how data is represented and stored.

Let's explore five useful strategies for reducing memory footprint in C++.

## 1. Use Indexes instead of Pointers

consider the following struct:

```cpp
struct Node{
  int value;
  Node* next;
};
```

On a typical 64-bit system, a pointer occupies 8 bytes.
If we have one million nodes, just the pointer fields consume approximately 8 MB of memory.
But what if we don't actually need full memory addresses?

We can use indexes instead.

```cpp
struct Node{
  int value;
  uint32_t next;
};
```

Now, assuming a 4-byte uint32_t, the reference to the next node occupies only 4 bytes instead of 8.
We have potentially halved the memory required for these references.

An index represents the position of an object inside a collection rather than its actual memory address.

for example:

```cpp
#include <vector>

struct Node{
  int value;
  uint32_t next;
};

std::vector<Node> nodes;
```

So instead of a literal "linked list" we treat it like an array.

This means, instead of storing pointer to another node, we can store its index:

```cpp
nodes[0].next = 1;
nodes[1].next = 2;
```

and we can retrieve the next node using:

```cpp
Node& nextNode = nodes[nodes[0].next];
```

**NOTE**: Indexes are not automatically smaller than pointers. A 64-bit index still occupies 8 bytes. Also, indexes require bounds and lifetime management. If elements are erased or rearranged, references may become invalid or point to different objects. Generational handles can help prevent stale-reference bugs.

## 2. Store Booleans Out-of-Band

Again, consider a struct with several fields:

```cpp
struct User{
  int id;
  bool isActive;
  bool isVerified;
  bool hasSubscription;
};
```

The compiler may introduce padding between members to ensure that each field is correctly aligned. This means the actual size of a structure may be larger than the sum of its member sizes.

We can inspect the actual size using:

```cpp
#include <iostream>

int main(){
  std::cout << sizeof(User) << '\n';
}
```

The exact result depends on the compiler, ABI, and platform.

Solution? Instead of storing boolean values alongside the other fields, we can store them separately.

For example:

```cpp
#include <cstdint>
#include <vector>

struct User{
  int id;
}

std::vector<User> users;

std::vector<bool> isActive;
std::vector<bool> isVerifies;
std::vector<bool> hasSubscription;
```

Now, the boolean information is maintained separately from the main object data.

An even more compact approach is to use *bit flags*.

how?

```cpp
#include <cstdint>

enum UserFlags : uint8_t {
  ACTIVE = 1 << 0,
  VERIFIED = 1 << 1,
  SUBSCRIBED = 1 << 2
};

uint8_t flags = 0;

// Enable flags
flags |= ACTIVE;
flags |= VERIFIED;

// Check whether a flag is enabled
if (flags & ACTIVE) {
    // User is active
}

// Disable a flag
flags &= ~ACTIVE;
```


A single byte can represent eight independent boolean flags.

For larger collections, std::vector<bool> and std::bitset can provide bit-packed storage.

**NOTE**: std::vector<bool> is a specialized bit-packed container. Its elements behave differently from ordinary bool references, so it is not always convenient. Also, bit packing can introduce extra operations and synchronization challenges when multiple threads modify different bits in the same underlying word.

## 3. Eliminate Padding with Structure of Arrays (SoA)

This is one of the most interesting techniques for improving memory efficiency and cache utilization.

### Array of Structures (AoS)

Suppose we are implementing a particle simulation:

```cpp
struct Particle{
  float x;
  float y;
  float velocityX;
  float velocityY;
};

std::vector<Particle> particles;
```

This is called **Array of Structures** and the memory conceptually looks like this:

```bash
Particle 1:
[x][y][velocityX][velocityY]

Particle 2:
[x][y][velocityX][velocityY]

Particle 3:
[x][y][velocityX][velocityY]
```

This is convenient when we frequently access all the properties of individual particles.

But, consider a situation where we only want to update particle positions. We need X and Y coordinates, but we don't necessarily need the velocity fileds during that operation.
The CPU may fetch cache lines containing data that the current operation doesn't use.

### Structure of Arrays (SoA)

Instead of grouping all properties into one structure, we can group similar properties together:

```cpp
struct ParticleSystem{
  std::vector<float> x;
  std::vector<float> y;
  std::vector<float> velocityX;
  std::vector<float> velocityY;
};
```

The memory layout now looks like this:

```bash
X coordinates:
[x1][x2][x3][x4][x5]

Y coordinates:
[y1][y2][y3][y4][y5]

X velocities:
[vx1][vx2][vx3][vx4][vx5]

Y velocities:
[vy1][vy2][vy3][vy4][vy5]
```

This can improve Cache locality, SIMD vectorization, reduced unnecessary memory traffic.

## 4. Store Sparse Data in Hash Maps

Consider a situation where we have one million possible entity IDs, but only 100 of them actually contain some additional data.

A straightforward approach would be to allocate an array containing one million entries

```cpp
struct EntityData {
    int health;
    int score;
};

std::vector<EntityData> entities(1'000'000);
```


We are allocating memory for every possible entity, even though only 100 entities contain meaningful data. This is wasteful.

*Sparse Data* is data where only a small fraction of the possible entries actually contain meaningful values.

Instead of allocating storage for every possible entry, we can store only the entries that exist:

```cpp
#include <unordered_map>

struct EntityData{
  int health;
  int score;
};

std::unordered_map<int, EntityData> entities;

entities[10] = {100, 500};
entities[250] = {80, 200};
entities[9000] = {50, 100};
```

Now, only three entities have allocated entries in our container. We avoid allocating storage for entities that don't have associated data

**NOTE**: `std::unordered_map` introduces additional memory overhead due to hash table buckets, hashing information and node management, allocator metdata, pointer-based node structs in common implementations. Therefore, a hashmap is not necessarily more memory-efficient than a vector. If 90% of your possible entries contain data, a dense vector may be significantly more efficient. For very sparse datasets, however, a hash map can be a good choice.

Other alternatives include:

- Sorted vectors of key-value pairs
- Flat hash maps
- Sparse sets
- Compressed sparse row (CSR) representations

## 5. Use Encodings instead of OOP/Polymorphism

virtual inheritance-based designs can introduce additional memory overhead:

```cpp
class Shape {
public:
    virtual void draw() = 0;
    virtual ~Shape() = default;
};

class Circle : public Shape {
public:
    float radius;

    void draw() override {
        // Draw circle
    }
};

class Rectangle : public Shape {
public:
    float width;
    float height;

    void draw() override {
        // Draw rectangle
    }
};
```


When we create objects of these classes, typical implementations use a virtual table pointer (vptr) to support runtime polymorphism.

On a typical 64-bit implementation, this pointer occupies 8 bytes per polymorphic object.

If we have millions of small objects, this overhead can become significant.

Alternative? Instead of relying on virtual functions, we can represent different object types using explicit encodings:

```cpp
enum class ShapeType{
  Circle,
  Rectangle
};

struct Shape{
  ShapeType type;

  float a;
  float b;
};
```

We can process the objects using a switch statement:

```cpp
void draw(const Shape& shape){
  switch(shape.type){
    case ShapeType::Circle:
      // use shape.a as radius
      break;

    case ShapeType::Rectangle:
      // use shape.a as width
      // use shape.b as height
      break;
  }
}
```

We have replaced virtual dispatch with explicit type-based dispatch

Another approach can include `std::variant` in modern C++:

```cpp
#include <variant>

struct Circle{
  float radius;
};

struct Rectangle{
  float width;
  float height;
};

using Shape = std::variant<Circle, Rectangle>;
```

then we can process them using `std::visit`

```cpp
void draw(const Shape& shape){
  std::visit([](const auto& obj)){
    using T = std::decay_t<decltype(obj)>;

    if constexpr(std::is_same_v<T, Circle>){
      std::cout << "Drawing circle\n";
    }
    else if constexpr(std::is_same_v<T, Rectangle>){
      std::cout << "Drawing rectangle\n";
    }
  }, shape);
}
```

**NOTE**: `std::variant` generally needs enough storage for its largest alternative, plus a discriminator and possible padding. Therefore, if one alternative is significantly larger than the others, every variant may consume more memory than expected.

## End Note

These techniques are useful, but none of them should be applied blindly.

A more compact data structure isn't necessarily faster. Sometimes, saving memory introduces additional computation, indirection, or complexity.

Before and after implementing an optimization, measure:

- sizeof() and alignof() for individual structures.
- Total memory consumption.
- Cache misses.
- Memory bandwidth.
- Execution time.
- Allocation counts.

Useful **Linux** tools include:

- perf – Hardware performance counters and profiling.
- heaptrack – Heap allocation profiling.
- Valgrind Massif – Heap memory consumption analysis.
- btop – General system resource monitoring.

Ultimately, good systems programming is about understanding the hardware and designing software that works with it rather than against it.
