# Error Handling in Effect

Effect distinguishes between two types of errors:
- **Expected Errors** - Typed in `E`, recoverable, part of your API contract
- **Unexpected Errors (Defects)** - Not in types, should crash the program

## Defining Custom Errors

### Using Data.TaggedError (Recommended)

```typescript
import { Data } from "effect"

// Simple tagged error
class NotFoundError extends Data.TaggedError("NotFoundError")<{
  readonly id: string
}> {}

class ValidationError extends Data.TaggedError("ValidationError")<{
  readonly field: string
  readonly message: string
}> {}

// Usage
Effect.fail(new NotFoundError({ id: "123" }))
Effect.fail(new ValidationError({ field: "email", message: "Invalid format" }))
```

### Using Schema for Errors

```typescript
import { Schema } from "effect"

class ApiError extends Schema.TaggedError<ApiError>()("ApiError", {
  status: Schema.Number,
  message: Schema.String
}) {}

// Automatically gets encoding/decoding support
```

## Creating Failures

```typescript
// Expected error (tracked in E)
const fail = Effect.fail(new NotFoundError({ id: "123" }))
// Type: Effect<never, NotFoundError, never>

// Unexpected error (defect, not in types)
const die = Effect.die("Something unexpected happened")
// Type: Effect<never, never, never>

// Die with cause
const dieMessage = Effect.dieMessage("Fatal error")

// Conditional failure
const checked = Effect.filterOrFail(
  getUser(id),
  (user) => user.isActive,
  () => new UserInactiveError()
)
```

## Catching Errors

### Catch Specific Error by Tag

```typescript
const program = getUser(id).pipe(
  Effect.catchTag("NotFoundError", (error) => 
    Effect.succeed({ id: error.id, name: "Unknown" })
  )
)
```

### Catch Multiple Tags

```typescript
const program = getUser(id).pipe(
  Effect.catchTags({
    NotFoundError: (e) => Effect.succeed(defaultUser),
    ValidationError: (e) => Effect.fail(new BadRequestError(e.message))
  })
)
```

### Catch All Errors

```typescript
const program = getUser(id).pipe(
  Effect.catchAll((error) => {
    // error is the union of all error types
    console.log("Error occurred:", error)
    return Effect.succeed(fallbackValue)
  })
)
```

### Catch and Map to Different Error

```typescript
const program = getUser(id).pipe(
  Effect.mapError((e) => new ServiceError({ cause: e }))
)
```

### Catch with Either

```typescript
const program = getUser(id).pipe(Effect.either)
// Type: Effect<Either<User, NotFoundError>, never, R>

const result = yield* program
if (Either.isRight(result)) {
  console.log("User:", result.right)
} else {
  console.log("Error:", result.left)
}
```

### Catch with Option

```typescript
const program = getUser(id).pipe(Effect.option)
// Type: Effect<Option<User>, never, R>

const result = yield* program
if (Option.isSome(result)) {
  console.log("User:", result.value)
} else {
  console.log("Not found")
}
```

## Fallback Strategies

```typescript
// Try alternative on failure
const program = primarySource.pipe(
  Effect.orElse(() => fallbackSource)
)

// Try alternative only for specific error
const program = primaryDb.pipe(
  Effect.orElseIf(
    (error) => error._tag === "ConnectionError",
    () => backupDb
  )
)

// Provide default value on failure
const program = getConfig("key").pipe(
  Effect.orElseSucceed(() => "default")
)
```

## Retry Strategies

```typescript
import { Schedule } from "effect"

// Retry 3 times
const program = effect.pipe(
  Effect.retry(Schedule.recurs(3))
)

// Retry with exponential backoff
const program = effect.pipe(
  Effect.retry(
    Schedule.exponential("100 millis").pipe(
      Schedule.compose(Schedule.recurs(5))
    )
  )
)

// Retry only specific errors
const program = effect.pipe(
  Effect.retry({
    schedule: Schedule.recurs(3),
    while: (error) => error._tag === "TransientError"
  })
)

// Retry with fallback
const program = effect.pipe(
  Effect.retryOrElse(
    Schedule.recurs(3),
    (error, _) => Effect.succeed(fallbackValue)
  )
)
```

## Error Accumulation

Sometimes you want to collect all errors instead of short-circuiting:

```typescript
// Validate all fields, collect errors
const validateUser = Effect.all(
  [validateName(name), validateEmail(email), validateAge(age)],
  { mode: "validate" }  // Collects all errors
)
// Type: Effect<[Name, Email, Age], [NameError, EmailError, AgeError], never>
```

## The Cause Type

Effect tracks the full cause of failures, including:
- **Fail** - Expected error
- **Die** - Unexpected error (defect)
- **Interrupt** - Fiber was interrupted
- **Sequential** - Multiple errors in sequence
- **Parallel** - Multiple errors in parallel

### Accessing Full Cause

```typescript
import { Cause, Exit } from "effect"

const exit = yield* Effect.exit(program)

if (Exit.isFailure(exit)) {
  const cause = exit.cause
  
  // Check cause type
  if (Cause.isFailure(cause)) {
    console.log("Expected error:", cause.error)
  } else if (Cause.isDie(cause)) {
    console.log("Defect:", cause.defect)
  } else if (Cause.isInterrupted(cause)) {
    console.log("Was interrupted")
  }
  
  // Get all failures
  const failures = Cause.failures(cause)
  
  // Get all defects
  const defects = Cause.defects(cause)
  
  // Pretty print
  console.log(Cause.pretty(cause))
}
```

### Sandboxing

Expose the full cause in the error channel:

```typescript
const sandboxed = Effect.sandbox(program)
// Type: Effect<A, Cause<E>, R>

// Catch interruption
const withInterruptHandling = sandboxed.pipe(
  Effect.catchSome((cause) =>
    Cause.isInterrupted(cause)
      ? Option.some(Effect.succeed("interrupted"))
      : Option.none()
  ),
  Effect.unsandbox
)
```

## Handling Defects

```typescript
// Catch all defects and convert to error
const safe = program.pipe(
  Effect.catchAllDefect((defect) =>
    Effect.fail(new UnexpectedError({ defect }))
  )
)

// Catch specific defect
const safe = program.pipe(
  Effect.catchSomeDefect((defect) =>
    defect instanceof TypeError
      ? Option.some(Effect.fail(new TypeMismatchError()))
      : Option.none()
  )
)

// Log defects without catching
const withLogging = program.pipe(
  Effect.tapDefect((cause) =>
    Effect.sync(() => console.error("Defect:", cause))
  )
)
```

## Ensuring Cleanup

```typescript
// Always run finalizer
const program = effect.pipe(
  Effect.ensuring(cleanup)
)

// Run finalizer on success
const program = effect.pipe(
  Effect.onExit((exit) =>
    Exit.isSuccess(exit)
      ? cleanup
      : Effect.void
  )
)

// Run finalizer on error
const program = effect.pipe(
  Effect.onError((cause) => logError(cause))
)
```

## Pattern: Result Types

```typescript
// Define a Result union
type Result<A> = 
  | { readonly _tag: "Success"; readonly value: A }
  | { readonly _tag: "NotFound" }
  | { readonly _tag: "ValidationError"; readonly message: string }

// Convert Effect to Result
const toResult = <A, E, R>(
  effect: Effect.Effect<A, E, R>
): Effect.Effect<Result<A>, never, R> =>
  effect.pipe(
    Effect.map((value) => ({ _tag: "Success" as const, value })),
    Effect.catchTag("NotFoundError", () =>
      Effect.succeed({ _tag: "NotFound" as const })
    ),
    Effect.catchTag("ValidationError", (e) =>
      Effect.succeed({ _tag: "ValidationError" as const, message: e.message })
    )
  )
```
