+++
date = '2026-11-27T21:42:13+05:30'
draft = false
comments = true
description = "In this blog, we'll understand what a thread pool is, why we need it, how it works internally, and eventually build a simple thread pool in C++ from scratch."
title = 'Thread Pool'
tags = ['cpp', 'multithreading', 'threads']
categories = ['Multithreading']
+++

## What and Why?

Imagine that we have a program that needs to perform 100 independent tasks.

For example:

- Processing 100 files
- Handling incoming network requests
- Performing background calculations
- Processing image data
- Executing database-related jobs

The simplest approach might be to create a new thread for every task.

```cpp
#include <iostream>
#include <thread>
#include <vector>

void process_task(int id)
{
    std::cout << "Processing task " << id << '\n';
}

int main()
{
    std::vector<std::thread> threads;

    for (int i = 0; i < 100; i++)
    {
        threads.emplace_back(process_task, i);
    }

    for (auto& thread : threads)
    {
        thread.join();
    }
}
```

**Problems with creating a thread for every task:**

1. Thread creation has overhead, it requires resources like stack space, scheduling structures and other OS-managed resources.

2. Too many threads can hurt performance as it may lead to:
  - Excessive context switching
  - Memory consumption
  - Scheduling overhead
  - Reduced cache efficiency

3. Threads might spend more time being created than doing useful work.

 A **Thread Pool** is a collection of worker threads that are created once and reused to execute tasks. Instead of creating a thread whenever a task arrives, we create a fixed number of threads when the pool is initialized. These threads remain alive and wait for tasks to become available.

It consists of three main components:

|Component | Responsibility |
|----------|----------------|
| Worker threads | Execute tasks |
| Task queue     | Holds tasks waiting to be executed |
| Synchronization mechanisms | Coordinate access to the queue and worker threads |

The basic workflow is:

1. Create a thread pool with a fixed number of worker threads
2. Submit tasks to the pool
3. Tasks are placed into a shared queue
4. Worker threads wait for tasks
5. When a task becomes available, a worker retrieves it
6. The worker executes it
7. The worker returns to waiting for another task

Worker threads are reused and we don't create a new thread for every task.

## The Task Queue

It is the heart of the thread pool. A queue generally allows FIFO ordering.
We can use `std::queue` to implement this:

```cpp
std::queue<std::function<void()>> tasks;
```

We want our queue to store different tasks, even though they may perform completely different operations. `std::function<void()>` gives us a common type representing a callable object that takes no arguments and returns nothing.

## Mutex

Our task queue is shared between multiple threads. Workers may attempt to remove tasks at the same time, while the main thread or other producers may attempt to insert new tasks. Without synchronization, we could have  multiple threads modifying the queue concurrently.

We use a mutex to protect the queue. Whenever we want to access the queue, we acquire the mutex. This ensures that only one thread can access the protected queue at a time. In our implementation, we'll use `std::lock_guard` to manage locking automatically.

```cpp
{
  std::lock_guard<std::mutex> lock(queue_mutex);
}
```

## Condition Variables

Should workers continously check whether the queue contains a task? This is called ***busy waiting**. The worker consumes CPU cycles even though there's nothing useful to do.

Instead, we want the worker to sleep until a task becomes available. This is where `std::condition_variables` comes in. A worker can wait on this condition variable and gets blocked until it is notified.

When a new task is submitted, the producer notifies a waiting worker:

```cpp
condition.notify_one();
```

The notified worker wakes up, checks the queue, and executes the task.

But, a worker might wake up when:

- A task is actually available
- Another worker already took the task
- The condition variable woke up spuriously

Therefore, we use a condition predicate to check whether the queue contains tasks or whether the pool is shutting down.

## The Worker Thread

The worker doesn't need to know what the task actually does.

It only needs to know how to retrieve and execute it.

This is an important design principle:
Workers should be responsible for execution, not for the business logic of individual tasks.

A worker might execute a network-related task, a file-processing task, or a computational task. Its implementation remains the same.

## Shutdown

When should worker threads stop?

If our thread pool is destroyed, we can't simply destroy the worker threads while they are still running.

We need to tell them that the pool is shutting down.

A common approach is to use a boolean flag:

```cpp
bool stop;
```

When the pool is shutting down:

```cpp
stop = true;
```

Workers check this flag while waiting for tasks.

We also need to notify all sleeping workers:

```cpp
condition.notify_all();
```

## Building a Thread Pool

Here is the full implementation, you can read it piece by piece:

```cpp
#include <iostream>
#include <thread>
#include <vector>
#include <queue>
#include <functional>
#include <mutex>
#include <condition_variable>

class ThreadPool{
private:
  std::vector<std::thread> workers;
  std::queue<std::function<void()>> tasks;

  std::mutex queue_mutex;
  std::condition_variable condition;

  bool stop;
public:
  ThreadPool(int thread_count) : stop(false){
    for(int i = 0; i < thread_count; i++){
      workers.emplace_back([this](){
        while(true){
          std::function<void()> task;
          {
            std::unique_lock<std::mutex> lock(queue_mutex);
            condition.wait(lock, [this](){
              return stop || !tasks.empty();
            });

            if(stop && tasks.empty()){
              return;
            }

            task = tasks.front();
            tasks.pop();
          }
          task();
        }
      });
    }
  }

  void submit(std::function<void> task){
    {
      std::lock_guard<std::mutex> lock(queue_mutex);
      if(stop){
        return;
      }
      tasks.push(task);
    }
    condition.notify_one();
  }

  ~ThreadPool(){
    {
      std::lock_guard<std::mutex> lock(queue_mutex);
      stop = true;
    }

    condition.notify_all();

    for(std::thread& worker : workers){
      worker.join();
    }
  }
};
```

## Using the Thread Pool

```cpp
int main(){
  ThreadPool pool(4);

  for(int i = 0; i < 10; i++){
    pool.submit([i](){
      std::cout << "Task " << i << "executed by thread "
                << std::this_thread::get_id() << '\n';
    });
  }
}
```

Compile it (on linux):

```bash
g++ -std=c++17 -Wall -Wextra -pthread main.cpp -o thread_pool
```

Run it:

```bash
./thread_pool
```
