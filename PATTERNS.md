# Common Patterns and Best Practices

## Project Structure

```
src/
├── domain/           # Domain models (Schema, types)
│   ├── User.ts
│   └── Order.ts
├── services/         # Service definitions and implementations
│   ├── UserService.ts
│   └── Database.ts
├── layers/           # Layer compositions
│   └── AppLayer.ts
├── http/             # HTTP handlers
│   └── routes.ts
└── main.ts           # Entry point
```

## Defining Domain Models

```typescript
// domain/User.ts
import { Schema } from "effect"

// Schema defines both the type and validation
export class User extends Schema.Class<User>("User")({
  id: Schema.String.pipe(Schema.brand("UserId")),
  email: Schema.String.pipe(
    Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)
  ),
  name: Schema.String.pipe(Schema.nonEmptyString()),
  createdAt: Schema.DateFromSelf,
  updatedAt: Schema.DateFromSelf
}) {}

export type UserId = User["id"]

// Define domain errors
export class UserNotFoundError extends Data.TaggedError("UserNotFoundError")<{
  readonly id: string
}> {}

export class UserValidationError extends Data.TaggedError("UserValidationError")<{
  readonly errors: ReadonlyArray<string>
}> {}
```

## Service Design Pattern

```typescript
// services/UserService.ts
import { Effect, Context, Layer } from "effect"
import { User, UserId, UserNotFoundError } from "../domain/User"

// 1. Define the service interface
export class UserService extends Context.Tag("UserService")<
  UserService,
  {
    readonly findById: (id: UserId) => Effect.Effect<User, UserNotFoundError>
    readonly findByEmail: (email: string) => Effect.Effect<User, UserNotFoundError>
    readonly create: (data: CreateUserInput) => Effect.Effect<User, UserValidationError>
    readonly update: (id: UserId, data: UpdateUserInput) => Effect.Effect<User, UserNotFoundError>
    readonly delete: (id: UserId) => Effect.Effect<void, UserNotFoundError>
  }
>() {}

// 2. Create the live implementation
export const UserServiceLive = Layer.effect(
  UserService,
  Effect.gen(function* () {
    const db = yield* Database
    
    return {
      findById: (id) =>
        Effect.gen(function* () {
          const row = yield* db.queryOne("SELECT * FROM users WHERE id = ?", [id])
          if (!row) {
            return yield* Effect.fail(new UserNotFoundError({ id }))
          }
          return yield* Schema.decodeUnknown(User)(row)
        }),
      
      findByEmail: (email) =>
        Effect.gen(function* () {
          const row = yield* db.queryOne("SELECT * FROM users WHERE email = ?", [email])
          if (!row) {
            return yield* Effect.fail(new UserNotFoundError({ id: email }))
          }
          return yield* Schema.decodeUnknown(User)(row)
        }),
        
      create: (data) =>
        Effect.gen(function* () {
          const id = yield* generateId()
          const now = new Date()
          const user = new User({ ...data, id, createdAt: now, updatedAt: now })
          yield* db.execute("INSERT INTO users ...", user)
          return user
        }),
        
      update: (id, data) =>
        Effect.gen(function* () {
          const existing = yield* UserService.findById(id)
          const updated = { ...existing, ...data, updatedAt: new Date() }
          yield* db.execute("UPDATE users SET ... WHERE id = ?", updated)
          return updated
        }),
        
      delete: (id) =>
        Effect.gen(function* () {
          const result = yield* db.execute("DELETE FROM users WHERE id = ?", [id])
          if (result.affectedRows === 0) {
            return yield* Effect.fail(new UserNotFoundError({ id }))
          }
        })
    }
  })
)
```

## HTTP Handler Pattern

```typescript
// http/routes.ts
import { Effect } from "effect"
import { UserService } from "../services/UserService"

// Define HTTP errors
class HttpError extends Data.TaggedError("HttpError")<{
  readonly status: number
  readonly message: string
}> {}

// Transform domain errors to HTTP errors
const toHttpError = (error: UserNotFoundError | UserValidationError): HttpError => {
  switch (error._tag) {
    case "UserNotFoundError":
      return new HttpError({ status: 404, message: `User ${error.id} not found` })
    case "UserValidationError":
      return new HttpError({ status: 400, message: error.errors.join(", ") })
  }
}

// Handler pattern
export const getUserHandler = (id: string) =>
  Effect.gen(function* () {
    const userService = yield* UserService
    const user = yield* userService.findById(id as UserId)
    return { status: 200, body: user }
  }).pipe(
    Effect.catchTag("UserNotFoundError", (e) =>
      Effect.succeed({ status: 404, body: { error: `User ${e.id} not found` } })
    )
  )

export const createUserHandler = (body: unknown) =>
  Effect.gen(function* () {
    const input = yield* Schema.decodeUnknown(CreateUserInput)(body)
    const userService = yield* UserService
    const user = yield* userService.create(input)
    return { status: 201, body: user }
  }).pipe(
    Effect.catchTag("ParseError", () =>
      Effect.succeed({ status: 400, body: { error: "Invalid input" } })
    ),
    Effect.catchTag("UserValidationError", (e) =>
      Effect.succeed({ status: 400, body: { error: e.errors } })
    )
  )
```

## Testing Pattern

```typescript
// __tests__/UserService.test.ts
import { Effect, Layer, TestClock } from "effect"
import { UserService, UserServiceLive } from "../services/UserService"

// Create test doubles
const MockDatabase = Layer.succeed(Database, {
  queryOne: () => Effect.succeed(null),
  execute: () => Effect.succeed({ affectedRows: 1 })
})

const TestUserService = UserServiceLive.pipe(
  Layer.provide(MockDatabase)
)

describe("UserService", () => {
  it("should return NotFound for missing user", async () => {
    const program = Effect.gen(function* () {
      const service = yield* UserService
      return yield* service.findById("nonexistent" as UserId)
    })
    
    const exit = await program.pipe(
      Effect.provide(TestUserService),
      Effect.exit,
      Effect.runPromise
    )
    
    expect(Exit.isFailure(exit)).toBe(true)
    if (Exit.isFailure(exit)) {
      const error = Cause.failureOption(exit.cause)
      expect(Option.isSome(error)).toBe(true)
      expect(error.value._tag).toBe("UserNotFoundError")
    }
  })
  
  it("should create user with timestamps", async () => {
    const program = Effect.gen(function* () {
      // Control time in tests
      yield* TestClock.setTime(new Date("2024-01-15").getTime())
      
      const service = yield* UserService
      const user = yield* service.create({ 
        email: "test@example.com", 
        name: "Test" 
      })
      
      expect(user.createdAt).toEqual(new Date("2024-01-15"))
      return user
    })
    
    await program.pipe(
      Effect.provide(TestUserService),
      Effect.runPromise
    )
  })
})
```

## Configuration Pattern

```typescript
// config/AppConfig.ts
import { Config, Effect, Layer } from "effect"

class AppConfig extends Context.Tag("AppConfig")<
  AppConfig,
  {
    readonly port: number
    readonly dbUrl: string
    readonly apiKey: Redacted.Redacted<string>
    readonly environment: "development" | "production"
  }
>() {}

const AppConfigLive = Layer.effect(
  AppConfig,
  Effect.gen(function* () {
    return {
      port: yield* Config.number("PORT").pipe(Config.withDefault(3000)),
      dbUrl: yield* Config.string("DATABASE_URL"),
      apiKey: yield* Config.redacted("API_KEY"),
      environment: yield* Config.literal("development", "production")("NODE_ENV")
        .pipe(Config.withDefault("development"))
    }
  })
)

// Use in application
const program = Effect.gen(function* () {
  const config = yield* AppConfig
  console.log(`Starting on port ${config.port} in ${config.environment} mode`)
})
```

## Resource Management Pattern

```typescript
// Database connection pool
const DatabasePool = Effect.acquireRelease(
  Effect.sync(() => createPool(config)),
  (pool) => Effect.promise(() => pool.end())
)

// File handle
const openFile = (path: string) =>
  Effect.acquireRelease(
    Effect.sync(() => fs.openSync(path, "r")),
    (fd) => Effect.sync(() => fs.closeSync(fd))
  )

// Multiple resources
const program = Effect.scoped(
  Effect.gen(function* () {
    const pool = yield* DatabasePool
    const file = yield* openFile("data.txt")
    
    // Use resources
    const data = yield* readFromFile(file)
    yield* insertIntoDb(pool, data)
  })
)
// Both resources are automatically cleaned up
```

## Concurrent Operations Pattern

```typescript
// Parallel with bounded concurrency
const processUsers = (userIds: string[]) =>
  Effect.forEach(
    userIds,
    (id) => processUser(id),
    { concurrency: 10 }  // Max 10 concurrent
  )

// Parallel with unbounded concurrency
const fetchAll = (urls: string[]) =>
  Effect.forEach(
    urls,
    (url) => fetch(url),
    { concurrency: "unbounded" }
  )

// Race multiple effects (first to complete wins)
const fastestApi = Effect.race(
  fetchFromApi1(query),
  fetchFromApi2(query)
)

// All must succeed, but run in parallel
const [users, orders, products] = yield* Effect.all([
  getUsers(),
  getOrders(),
  getProducts()
], { concurrency: "unbounded" })
```

## Retry with Backoff Pattern

```typescript
import { Schedule } from "effect"

// Exponential backoff with jitter
const retrySchedule = Schedule.exponential("100 millis").pipe(
  Schedule.jittered,
  Schedule.compose(Schedule.recurs(5)),
  Schedule.compose(Schedule.elapsed.pipe(
    Schedule.whileOutput((elapsed) => elapsed < Duration.seconds(30))
  ))
)

const fetchWithRetry = (url: string) =>
  Effect.tryPromise(() => fetch(url)).pipe(
    Effect.retry(retrySchedule)
  )

// Retry only specific errors
const fetchWithSelectiveRetry = (url: string) =>
  Effect.tryPromise(() => fetch(url)).pipe(
    Effect.retry({
      schedule: retrySchedule,
      while: (error) => 
        error instanceof NetworkError || 
        error instanceof TimeoutError
    })
  )
```

## Logging Pattern

```typescript
import { Effect, Logger, LogLevel } from "effect"

// Use built-in logging
const program = Effect.gen(function* () {
  yield* Effect.log("Starting process")
  yield* Effect.logDebug("Debug info")
  yield* Effect.logWarning("Warning message")
  yield* Effect.logError("Error occurred")
  
  // Log with annotations
  yield* Effect.log("Processing user").pipe(
    Effect.annotateLogs({ userId: "123", action: "update" })
  )
})

// Set log level
const withLogLevel = program.pipe(
  Logger.withMinimumLogLevel(LogLevel.Debug)
)

// Custom logger
const customLogger = Logger.make(({ logLevel, message, annotations }) => {
  console.log(JSON.stringify({
    level: logLevel._tag,
    message,
    ...annotations
  }))
})

const withCustomLogger = program.pipe(
  Effect.provide(Logger.replace(Logger.defaultLogger, customLogger))
)
```

## Best Practices

### 1. Use Generators for Readability

```typescript
// Prefer this
const program = Effect.gen(function* () {
  const user = yield* getUser(id)
  const profile = yield* getProfile(user.profileId)
  return { user, profile }
})

// Over deeply nested pipes
const program = getUser(id).pipe(
  Effect.flatMap((user) =>
    getProfile(user.profileId).pipe(
      Effect.map((profile) => ({ user, profile }))
    )
  )
)
```

### 2. Define Errors as Tagged Classes

```typescript
// Use Data.TaggedError for easy pattern matching
class NotFoundError extends Data.TaggedError("NotFoundError")<{
  readonly resource: string
  readonly id: string
}> {}

// Easy to catch by tag
effect.pipe(
  Effect.catchTag("NotFoundError", (e) => handleNotFound(e))
)
```

### 3. Keep Services Focused

```typescript
// Good: Focused services
class UserRepository { /* CRUD for users */ }
class EmailService { /* sending emails */ }
class AuthService { /* authentication */ }

// Avoid: Monolithic service
class UserService { /* CRUD + emails + auth + ... */ }
```

### 4. Use Layers for Dependency Graphs

```typescript
// Define clear dependency relationships
const AppLive = Layer.merge(
  HttpServerLive,
  UserServiceLive
).pipe(
  Layer.provide(DatabaseLive),
  Layer.provide(ConfigLive)
)

// Single entry point
Effect.runPromise(main.pipe(Effect.provide(AppLive)))
```

### 5. Handle All Errors Explicitly

```typescript
// Be explicit about error handling
const handler = effect.pipe(
  Effect.catchTags({
    NotFoundError: (e) => ...,
    ValidationError: (e) => ...,
    DatabaseError: (e) => ...
  }),
  // Or provide default for unexpected errors
  Effect.catchAll((e) => Effect.succeed(defaultValue))
)
```

### 6. Use Schema for All External Data

```typescript
// Always validate external input
const handleRequest = (body: unknown) =>
  Effect.gen(function* () {
    const input = yield* Schema.decodeUnknown(RequestSchema)(body)
    // input is now fully typed and validated
    return yield* processInput(input)
  })
```
