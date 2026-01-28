# Concurrency and Fibers

Effect provides powerful concurrency primitives based on fibers (lightweight virtual threads).

## Basic Concurrency

### Parallel Execution

```typescript
import { Effect } from "effect"

// Run effects in parallel, collect all results
const [a, b, c] = yield* Effect.all(
  [effectA, effectB, effectC],
  { concurrency: "unbounded" }
)

// With bounded concurrency
const results = yield* Effect.forEach(
  items,
  (item) => processItem(item),
  { concurrency: 5 }  // Max 5 concurrent
)

// Sequential (default)
const results = yield* Effect.all([effectA, effectB, effectC])
```

### Racing

```typescript
// First to complete wins (others are interrupted)
const winner = yield* Effect.race(effectA, effectB)

// First success wins (errors are ignored unless all fail)
const winner = yield* Effect.raceAll([effectA, effectB, effectC])

// Race with fallback
const result = yield* Effect.raceFirst(mainEffect, timeoutEffect)
```

### Interruption

```typescript
// Make an effect interruptible (default)
const interruptible = effect.pipe(Effect.interruptible)

// Make an effect uninterruptible
const uninterruptible = effect.pipe(Effect.uninterruptible)

// Uninterruptible region
const critical = Effect.uninterruptible(
  Effect.gen(function* () {
    yield* startTransaction()
    yield* doWork()
    yield* commitTransaction()
  })
)
```

## Fibers

Fibers are lightweight virtual threads that Effect uses for concurrency.

### Forking Fibers

```typescript
import { Effect, Fiber } from "effect"

const program = Effect.gen(function* () {
  // Fork effect to run in background
  const fiber = yield* Effect.fork(longRunningTask)
  
  // Do other work while fiber runs
  yield* doOtherWork()
  
  // Wait for fiber to complete
  const result = yield* Fiber.join(fiber)
  
  return result
})
```

### Fiber Operations

```typescript
// Join - wait for completion, get result
const result = yield* Fiber.join(fiber)

// Await - wait for completion, get Exit
const exit = yield* Fiber.await(fiber)
if (Exit.isSuccess(exit)) {
  console.log("Succeeded with:", exit.value)
} else {
  console.log("Failed with:", exit.cause)
}

// Poll - check if done without waiting
const maybeExit = yield* Fiber.poll(fiber)
// Option<Exit<A, E>>

// Interrupt - cancel the fiber
yield* Fiber.interrupt(fiber)

// Interrupt with timeout
const result = yield* fiber.pipe(
  Fiber.interruptFork,
  Effect.timeout("5 seconds")
)
```

### Fork Variants

```typescript
// Regular fork - linked to parent (interrupted when parent completes)
const fiber = yield* Effect.fork(effect)

// Fork daemon - independent of parent
const fiber = yield* Effect.forkDaemon(effect)

// Fork scoped - tied to current scope
const fiber = yield* Effect.forkScoped(effect)

// Fork in specific scope
const fiber = yield* scope.pipe(Effect.forkIn(scope))
```

## Deferred

A one-shot variable that can be set once and awaited multiple times.

```typescript
import { Deferred, Effect } from "effect"

const program = Effect.gen(function* () {
  // Create a deferred
  const deferred = yield* Deferred.make<string, Error>()
  
  // Fork a fiber that will complete the deferred
  yield* Effect.fork(
    Effect.gen(function* () {
      yield* Effect.sleep("2 seconds")
      yield* Deferred.succeed(deferred, "Hello!")
    })
  )
  
  // Wait for the deferred (blocks until completed)
  const value = yield* Deferred.await(deferred)
  // value: "Hello!"
  
  return value
})
```

### Deferred Operations

```typescript
// Complete with success
yield* Deferred.succeed(deferred, value)

// Complete with failure
yield* Deferred.fail(deferred, error)

// Complete with effect
yield* Deferred.complete(deferred, effect)

// Check if already completed
const isDone = yield* Deferred.isDone(deferred)

// Poll without waiting
const maybeValue = yield* Deferred.poll(deferred)
// Option<Effect<A, E>>
```

## Ref (Mutable State)

Thread-safe mutable reference.

```typescript
import { Ref, Effect } from "effect"

const program = Effect.gen(function* () {
  // Create a ref with initial value
  const counter = yield* Ref.make(0)
  
  // Read current value
  const value = yield* Ref.get(counter)
  
  // Set new value
  yield* Ref.set(counter, 10)
  
  // Update value
  yield* Ref.update(counter, (n) => n + 1)
  
  // Get and update
  const old = yield* Ref.getAndUpdate(counter, (n) => n + 1)
  
  // Modify and return something
  const [oldValue, newValue] = yield* Ref.modify(counter, (n) => [
    [n, n + 1],  // [returned value, new state]
    n + 1
  ])
})
```

### Concurrent Counter Example

```typescript
const program = Effect.gen(function* () {
  const counter = yield* Ref.make(0)
  
  // Increment from multiple fibers
  yield* Effect.forEach(
    Array.range(0, 100),
    (_) => Ref.update(counter, (n) => n + 1),
    { concurrency: "unbounded" }
  )
  
  const final = yield* Ref.get(counter)
  // final: 100 (always, despite concurrent updates)
})
```

## Queue

Concurrent queue for producer/consumer patterns.

```typescript
import { Queue, Effect } from "effect"

const program = Effect.gen(function* () {
  // Create a bounded queue
  const queue = yield* Queue.bounded<number>(100)
  
  // Offer item (blocks if full for bounded queue)
  yield* Queue.offer(queue, 1)
  
  // Offer multiple
  yield* Queue.offerAll(queue, [1, 2, 3])
  
  // Take item (blocks if empty)
  const item = yield* Queue.take(queue)
  
  // Take all available
  const items = yield* Queue.takeAll(queue)
  
  // Poll (non-blocking)
  const maybeItem = yield* Queue.poll(queue)
  // Option<number>
  
  // Check size
  const size = yield* Queue.size(queue)
  
  // Shutdown queue
  yield* Queue.shutdown(queue)
})
```

### Queue Types

```typescript
// Bounded - blocks producers when full
const bounded = yield* Queue.bounded<string>(100)

// Unbounded - never blocks producers
const unbounded = yield* Queue.unbounded<string>()

// Dropping - drops new items when full
const dropping = yield* Queue.dropping<string>(100)

// Sliding - drops oldest items when full
const sliding = yield* Queue.sliding<string>(100)
```

### Producer/Consumer Pattern

```typescript
const program = Effect.gen(function* () {
  const queue = yield* Queue.bounded<Task>(10)
  
  // Start producer
  yield* Effect.fork(
    Effect.forever(
      Effect.gen(function* () {
        const task = yield* getNextTask()
        yield* Queue.offer(queue, task)
      })
    )
  )
  
  // Start multiple consumers
  yield* Effect.forEach(
    Array.range(0, 5),
    (_) => Effect.fork(
      Effect.forever(
        Effect.gen(function* () {
          const task = yield* Queue.take(queue)
          yield* processTask(task)
        })
      )
    ),
    { discard: true }
  )
})
```

## Semaphore

Limit concurrent access to a resource.

```typescript
import { Effect } from "effect"

const program = Effect.gen(function* () {
  // Create semaphore with 3 permits
  const semaphore = yield* Effect.makeSemaphore(3)
  
  // Acquire and release manually
  yield* semaphore.take(1)
  yield* doWork()
  yield* semaphore.release(1)
  
  // Or use withPermits (safer)
  yield* semaphore.withPermits(1)(doWork)
  
  // Multiple permits
  yield* semaphore.withPermits(2)(heavyWork)
})
```

### Rate Limiting Pattern

```typescript
const rateLimitedFetch = (urls: string[]) =>
  Effect.gen(function* () {
    const semaphore = yield* Effect.makeSemaphore(5)  // Max 5 concurrent
    
    return yield* Effect.forEach(
      urls,
      (url) => semaphore.withPermits(1)(
        Effect.tryPromise(() => fetch(url))
      ),
      { concurrency: "unbounded" }
    )
  })
```

## PubSub

Publish/subscribe messaging.

```typescript
import { PubSub, Effect } from "effect"

const program = Effect.gen(function* () {
  // Create a pubsub
  const pubsub = yield* PubSub.bounded<string>(100)
  
  // Subscribe (returns a queue)
  const subscription = yield* PubSub.subscribe(pubsub)
  
  // Publish message (goes to all subscribers)
  yield* PubSub.publish(pubsub, "Hello!")
  
  // Receive from subscription
  const message = yield* Queue.take(subscription)
})
```

### Broadcast Pattern

```typescript
const program = Effect.gen(function* () {
  const events = yield* PubSub.unbounded<Event>()
  
  // Multiple subscribers
  const sub1 = yield* PubSub.subscribe(events)
  const sub2 = yield* PubSub.subscribe(events)
  
  // Start subscriber fibers
  yield* Effect.fork(
    Effect.forever(
      Queue.take(sub1).pipe(Effect.tap(handleEventA))
    )
  )
  
  yield* Effect.fork(
    Effect.forever(
      Queue.take(sub2).pipe(Effect.tap(handleEventB))
    )
  )
  
  // Publisher
  yield* Effect.forever(
    getNextEvent().pipe(
      Effect.flatMap((event) => PubSub.publish(events, event))
    )
  )
})
```

## Synchronization Patterns

### Mutex (Single Access)

```typescript
const mutex = yield* Effect.makeSemaphore(1)

const criticalSection = mutex.withPermits(1)(
  Effect.gen(function* () {
    // Only one fiber can be here at a time
    yield* updateSharedResource()
  })
)
```

### Barrier (Wait for All)

```typescript
const waitForAll = (n: number) =>
  Effect.gen(function* () {
    const counter = yield* Ref.make(0)
    const barrier = yield* Deferred.make<void>()
    
    return {
      arrive: Effect.gen(function* () {
        const current = yield* Ref.updateAndGet(counter, (c) => c + 1)
        if (current >= n) {
          yield* Deferred.succeed(barrier, undefined)
        }
        yield* Deferred.await(barrier)
      })
    }
  })
```

### CountDownLatch

```typescript
const countDownLatch = (initial: number) =>
  Effect.gen(function* () {
    const counter = yield* Ref.make(initial)
    const done = yield* Deferred.make<void>()
    
    return {
      countDown: Effect.gen(function* () {
        const remaining = yield* Ref.updateAndGet(counter, (n) => Math.max(0, n - 1))
        if (remaining === 0) {
          yield* Deferred.succeed(done, undefined)
        }
      }),
      await: Deferred.await(done)
    }
  })
```
