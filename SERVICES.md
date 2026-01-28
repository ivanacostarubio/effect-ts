# Services and Dependency Injection

Effect provides a powerful dependency injection system using:
- **Context.Tag** - Define service interfaces
- **Context** - Container for service instances  
- **Layer** - Build and compose service implementations

## Defining Services

### Using Context.Tag

```typescript
import { Context, Effect } from "effect"

// Define the service interface
class UserRepository extends Context.Tag("UserRepository")<
  UserRepository,
  {
    readonly findById: (id: string) => Effect.Effect<User, NotFoundError>
    readonly save: (user: User) => Effect.Effect<void, DatabaseError>
    readonly delete: (id: string) => Effect.Effect<void, DatabaseError>
  }
>() {}

// The first type parameter is the Tag itself (for type identity)
// The second is the service interface
```

### Using Effect.Tag (Simpler)

```typescript
class UserRepository extends Effect.Tag("UserRepository")<
  UserRepository,
  {
    readonly findById: (id: string) => Effect.Effect<User, NotFoundError>
    readonly save: (user: User) => Effect.Effect<void>
  }
>() {}

// Effect.Tag adds static accessors for methods
// You can use: UserRepository.findById(id) directly
```

## Using Services

### In Generator Style

```typescript
const program = Effect.gen(function* () {
  // Get the service instance
  const userRepo = yield* UserRepository
  
  // Use service methods
  const user = yield* userRepo.findById("123")
  user.name = "Updated"
  yield* userRepo.save(user)
  
  return user
})
// Type: Effect<User, NotFoundError | DatabaseError, UserRepository>
```

### With Effect.Tag Static Accessors

```typescript
// Effect.Tag provides static method shortcuts
const program = Effect.gen(function* () {
  const user = yield* UserRepository.findById("123")
  yield* UserRepository.save(user)
  return user
})
```

### Using Pipe Style

```typescript
const program = UserRepository.pipe(
  Effect.flatMap((repo) => repo.findById("123")),
  Effect.flatMap((user) => {
    user.name = "Updated"
    return UserRepository.pipe(
      Effect.flatMap((repo) => repo.save(user))
    )
  })
)
```

## Creating Layers

### Layer.succeed (Simple Implementation)

```typescript
const UserRepositoryLive = Layer.succeed(UserRepository, {
  findById: (id) => 
    Effect.succeed({ id, name: "John", email: "john@example.com" }),
  save: (user) => 
    Effect.succeed(undefined),
  delete: (id) => 
    Effect.succeed(undefined)
})
```

### Layer.effect (Implementation with Effects)

```typescript
const UserRepositoryLive = Layer.effect(
  UserRepository,
  Effect.gen(function* () {
    // Can run setup effects here
    const config = yield* Config.string("DATABASE_URL")
    const db = yield* connectToDatabase(config)
    
    return {
      findById: (id) => 
        Effect.tryPromise({
          try: () => db.query(`SELECT * FROM users WHERE id = ?`, [id]),
          catch: (e) => new DatabaseError(e)
        }),
      save: (user) =>
        Effect.tryPromise({
          try: () => db.query(`INSERT INTO users ...`, [user]),
          catch: (e) => new DatabaseError(e)
        }),
      delete: (id) =>
        Effect.tryPromise({
          try: () => db.query(`DELETE FROM users WHERE id = ?`, [id]),
          catch: (e) => new DatabaseError(e)
        })
    }
  })
)
```

### Layer.scoped (With Resource Management)

```typescript
const DatabaseLive = Layer.scoped(
  Database,
  Effect.gen(function* () {
    // Acquire connection pool
    const pool = yield* Effect.acquireRelease(
      createPool(config),
      (pool) => Effect.promise(() => pool.end())
    )
    
    return {
      query: (sql, params) => 
        Effect.tryPromise(() => pool.query(sql, params))
    }
  })
)
```

## Composing Layers

### Vertical Composition (Dependencies)

```typescript
// UserRepositoryLive depends on Database
const UserRepositoryLive = Layer.effect(
  UserRepository,
  Effect.gen(function* () {
    const db = yield* Database  // Get Database service
    
    return {
      findById: (id) => db.query("SELECT ...", [id]),
      save: (user) => db.query("INSERT ...", [user])
    }
  })
)

// Provide the dependency
const fullLayer = UserRepositoryLive.pipe(
  Layer.provide(DatabaseLive)
)
// or
const fullLayer = Layer.provide(UserRepositoryLive, DatabaseLive)
```

### Horizontal Composition (Merge)

```typescript
// Combine multiple independent layers
const AppLayer = Layer.mergeAll(
  UserRepositoryLive,
  EmailServiceLive,
  LoggerLive
)
// Provides: UserRepository | EmailService | Logger
```

### Building Complex Graphs

```typescript
// Define layers with dependencies
const ConfigLive = Layer.succeed(Config, { ... })
const DatabaseLive = Layer.effect(Database, ...) // needs Config
const CacheLive = Layer.effect(Cache, ...)       // needs Config
const UserRepoLive = Layer.effect(UserRepo, ...) // needs Database + Cache

// Compose the full application layer
const AppLive = UserRepoLive.pipe(
  Layer.provide(DatabaseLive),
  Layer.provide(CacheLive),
  Layer.provideMerge(ConfigLive)
)

// Or use Layer.provide with merged dependencies
const AppLive = Layer.provide(
  UserRepoLive,
  Layer.merge(DatabaseLive, CacheLive).pipe(
    Layer.provide(ConfigLive)
  )
)
```

## Providing Services

### Provide Layer to Effect

```typescript
const program = Effect.gen(function* () {
  const user = yield* UserRepository.findById("123")
  return user
})

// Provide layer
const runnable = program.pipe(Effect.provide(UserRepositoryLive))
// Type: Effect<User, NotFoundError, never>

// Run
await Effect.runPromise(runnable)
```

### Provide Service Directly

```typescript
const runnable = program.pipe(
  Effect.provideService(UserRepository, {
    findById: (id) => Effect.succeed({ id, name: "Test" }),
    save: () => Effect.succeed(undefined)
  })
)
```

## Testing with Mock Services

```typescript
// Create test implementation
const UserRepositoryTest = Layer.succeed(UserRepository, {
  findById: (id) => 
    id === "123"
      ? Effect.succeed({ id: "123", name: "Test User" })
      : Effect.fail(new NotFoundError({ id })),
  save: () => Effect.succeed(undefined),
  delete: () => Effect.succeed(undefined)
})

// Test
describe("UserService", () => {
  it("should find user", async () => {
    const result = await program.pipe(
      Effect.provide(UserRepositoryTest),
      Effect.runPromise
    )
    expect(result.name).toBe("Test User")
  })
})
```

## Layer Memoization

By default, layers are memoized - they're only created once even if used multiple times:

```typescript
const program = Effect.gen(function* () {
  // Both use the same Database instance
  const repo1 = yield* UserRepository
  const repo2 = yield* OrderRepository
})

// Database layer is constructed once
const app = program.pipe(
  Effect.provide(
    Layer.merge(UserRepositoryLive, OrderRepositoryLive).pipe(
      Layer.provide(DatabaseLive)
    )
  )
)
```

### Disable Memoization

```typescript
const FreshDatabaseLive = Layer.fresh(DatabaseLive)
// Creates new instance each time
```

## ManagedRuntime

For applications that need to share a runtime across multiple entry points:

```typescript
import { ManagedRuntime } from "effect"

// Create runtime from layers
const runtime = ManagedRuntime.make(AppLive)

// Use in different places
export async function handleRequest(req: Request) {
  return runtime.runPromise(
    Effect.gen(function* () {
      const userRepo = yield* UserRepository
      return yield* userRepo.findById(req.params.id)
    })
  )
}

// Cleanup on shutdown
await runtime.dispose()
```

## Default Services

Effect provides built-in services automatically:

```typescript
// Clock - for time operations
const now = yield* Clock.currentTimeMillis

// Random - for random values
const n = yield* Random.nextInt

// Console - for console output
yield* Console.log("Hello")

// These don't need to be provided - they're always available
```

## Pattern: Service with Constructor

```typescript
class HttpClient extends Effect.Tag("HttpClient")<
  HttpClient,
  {
    readonly get: (url: string) => Effect.Effect<Response, HttpError>
    readonly post: (url: string, body: unknown) => Effect.Effect<Response, HttpError>
  }
>() {
  // Static factory for creating the layer
  static Live = Layer.succeed(this, {
    get: (url) => Effect.tryPromise({
      try: () => fetch(url),
      catch: (e) => new HttpError({ cause: e })
    }),
    post: (url, body) => Effect.tryPromise({
      try: () => fetch(url, { method: "POST", body: JSON.stringify(body) }),
      catch: (e) => new HttpError({ cause: e })
    })
  })
}

// Usage
const app = program.pipe(Effect.provide(HttpClient.Live))
```
