# Effect Core Concepts

## The Effect Type

```typescript
Effect<A, E, R>
```

- `A` (Success) - The type of value produced on successful completion
- `E` (Error) - The type of expected/recoverable errors
- `R` (Requirements) - The services/context needed to run the effect

### Type Parameter Conventions

```typescript
// Effect that succeeds with number, never fails, no requirements
Effect<number>           // E defaults to never, R defaults to never

// Effect that may fail with string error
Effect<number, string>   // R defaults to never

// Effect that requires a service
Effect<number, string, UserService>
```

## Creating Effects

### From Values

```typescript
import { Effect } from "effect"

// Immediate success
const success = Effect.succeed(42)
// Type: Effect<number, never, never>

// Lazy success (for side effects or expensive computations)
const lazy = Effect.sync(() => {
  console.log("Computing...")
  return 42
})
// Type: Effect<number, never, never>

// Immediate failure
const failure = Effect.fail(new Error("Something went wrong"))
// Type: Effect<never, Error, never>

// Unexpected failure (defect)
const defect = Effect.die("This should never happen")
// Type: Effect<never, never, never>
```

### From Functions That May Throw

```typescript
// Synchronous function that may throw
const parsed = Effect.try({
  try: () => JSON.parse('{"name": "John"}'),
  catch: (error) => new ParseError(String(error))
})
// Type: Effect<unknown, ParseError, never>

// Async function (Promise) that may throw
const fetched = Effect.tryPromise({
  try: () => fetch("https://api.example.com/data"),
  catch: (error) => new FetchError(String(error))
})
// Type: Effect<Response, FetchError, never>

// Simple tryPromise (error becomes UnknownException)
const simple = Effect.tryPromise(() => fetch(url))
// Type: Effect<Response, UnknownException, never>
```

### From Promises

```typescript
// Promise that never rejects (careful!)
const fromPromise = Effect.promise(() => Promise.resolve(42))
// Type: Effect<number, never, never>

// With abort signal support
const withAbort = Effect.tryPromise({
  try: (signal) => fetch(url, { signal }),
  catch: (e) => new FetchError(e)
})
```

### From Callbacks

```typescript
const readFile = Effect.async<string, NodeJS.ErrnoException>((resume) => {
  fs.readFile("file.txt", "utf8", (err, data) => {
    if (err) {
      resume(Effect.fail(err))
    } else {
      resume(Effect.succeed(data))
    }
  })
})
```

## Running Effects

### Async Execution

```typescript
// Get the success value (throws on error)
const value = await Effect.runPromise(effect)

// Get Exit (success or failure info)
const exit = await Effect.runPromiseExit(effect)
if (Exit.isSuccess(exit)) {
  console.log(exit.value)
} else {
  console.log(exit.cause)
}
```

### Sync Execution

```typescript
// Only for effects that don't do async work
const value = Effect.runSync(effect)

// Get Exit
const exit = Effect.runSyncExit(effect)
```

### Fork as Fiber

```typescript
// Start effect in background
const fiber = Effect.runFork(effect)

// Later: await or interrupt
const result = await Fiber.await(fiber)
await Fiber.interrupt(fiber)
```

## Composition with Generators (Recommended)

The generator syntax provides the cleanest way to compose effects:

```typescript
const program = Effect.gen(function* () {
  // yield* unwraps the effect and returns its success value
  // If any effect fails, the whole generator short-circuits
  const user = yield* getUser(userId)
  const profile = yield* getProfile(user.profileId)
  const posts = yield* getPosts(user.id)
  
  return {
    user,
    profile,
    posts
  }
})
```

### Type Inference

```typescript
// Types are automatically inferred and combined
const program = Effect.gen(function* () {
  const a = yield* Effect.succeed(1)              // number
  const b = yield* Effect.fail("error")           // never (short-circuits)
  const c = yield* Effect.succeed("hello")        // string
  return a + c.length
})
// Type: Effect<number, string, never>
```

## Composition with Pipe

```typescript
import { pipe } from "effect"

// Using pipe function
const result = pipe(
  Effect.succeed(1),
  Effect.map(n => n * 2),
  Effect.flatMap(n => Effect.succeed(n + 1))
)

// Using .pipe() method (no import needed)
const result = Effect.succeed(1).pipe(
  Effect.map(n => n * 2),
  Effect.flatMap(n => Effect.succeed(n + 1))
)
```

### Common Operators

```typescript
// Transform success value
Effect.map(effect, (a) => a * 2)

// Chain effects (flatMap)
Effect.flatMap(effect, (a) => Effect.succeed(a * 2))

// Combine map + flatMap
Effect.andThen(effect, (a) => a * 2)           // map
Effect.andThen(effect, (a) => otherEffect)     // flatMap
Effect.andThen(effect, otherEffect)            // chain (ignore first result)

// Run effect for side effect, keep original value
Effect.tap(effect, (a) => Console.log(a))

// Ignore success value
Effect.asVoid(effect)
// or
Effect.map(effect, () => undefined)
```

## Combining Multiple Effects

```typescript
// Tuple of results (sequential by default)
const [a, b, c] = yield* Effect.all([effectA, effectB, effectC])

// Parallel execution
const [a, b, c] = yield* Effect.all([effectA, effectB, effectC], {
  concurrency: "unbounded"  // or a number like 5
})

// Object of results
const { user, profile } = yield* Effect.all({
  user: getUser(id),
  profile: getProfile(id)
})

// First to succeed
const result = yield* Effect.race(effectA, effectB)

// All results, even failures
const results = yield* Effect.allSettled([effectA, effectB])
// Type: [Exit<A1, E1>, Exit<A2, E2>]
```

## Control Flow

```typescript
// Conditional
const result = yield* condition 
  ? Effect.succeed("yes") 
  : Effect.succeed("no")

// if/then with Effect.if
const result = yield* Effect.if(condition, {
  onTrue: () => Effect.succeed("yes"),
  onFalse: () => Effect.succeed("no")
})

// Loop with forEach
yield* Effect.forEach(items, (item) => processItem(item))

// Parallel forEach
yield* Effect.forEach(items, processItem, { concurrency: 5 })

// Loop with reduce
const total = yield* Effect.reduce(
  numbers,
  0,
  (acc, n) => Effect.succeed(acc + n)
)

// Repeat
yield* effect.pipe(Effect.repeat(Schedule.recurs(3)))

// Retry
yield* effect.pipe(Effect.retry(Schedule.exponential("100 millis")))
```

## Delays and Timing

```typescript
// Sleep
yield* Effect.sleep("1 second")

// Delay effect execution
yield* effect.pipe(Effect.delay("500 millis"))

// Timeout
const result = yield* effect.pipe(
  Effect.timeout("5 seconds")
)
// Type: Effect<A | undefined, E, R>

// Timeout with error
const result = yield* effect.pipe(
  Effect.timeoutFail({
    duration: "5 seconds",
    onTimeout: () => new TimeoutError()
  })
)
```
