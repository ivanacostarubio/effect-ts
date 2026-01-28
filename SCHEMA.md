# Schema - Data Validation and Transformation

Effect Schema provides type-safe data validation, encoding, and decoding.

## Basic Usage

```typescript
import { Schema } from "effect"

// Define a schema
const User = Schema.Struct({
  id: Schema.String,
  name: Schema.String,
  age: Schema.Number
})

// Infer TypeScript type
type User = Schema.Schema.Type<typeof User>
// { readonly id: string; readonly name: string; readonly age: number }
```

## Primitive Schemas

```typescript
Schema.String        // string
Schema.Number        // number
Schema.Boolean       // boolean
Schema.BigInt        // bigint
Schema.Symbol        // symbol
Schema.Undefined     // undefined
Schema.Null          // null
Schema.Unknown       // unknown
Schema.Any           // any
Schema.Never         // never
Schema.Void          // void
```

## Literal and Union

```typescript
// Literal values
const Status = Schema.Literal("pending", "active", "completed")
type Status = Schema.Schema.Type<typeof Status>
// "pending" | "active" | "completed"

// Union of schemas
const StringOrNumber = Schema.Union(Schema.String, Schema.Number)

// Nullable
const NullableString = Schema.NullOr(Schema.String)  // string | null
const OptionalString = Schema.UndefinedOr(Schema.String)  // string | undefined
const NullishString = Schema.NullishOr(Schema.String)  // string | null | undefined
```

## Struct (Object)

```typescript
const Person = Schema.Struct({
  name: Schema.String,
  age: Schema.Number,
  email: Schema.optional(Schema.String),  // Optional field
  role: Schema.optionalWith(Schema.String, { default: () => "user" })  // With default
})

// Extend structs
const Employee = Schema.Struct({
  ...Person.fields,
  department: Schema.String,
  salary: Schema.Number
})
```

## Arrays and Records

```typescript
// Array
const Names = Schema.Array(Schema.String)
// string[]

// Non-empty array
const NonEmptyNames = Schema.NonEmptyArray(Schema.String)

// Record (dictionary)
const Scores = Schema.Record({
  key: Schema.String,
  value: Schema.Number
})
// Record<string, number>

// Tuple
const Point = Schema.Tuple(Schema.Number, Schema.Number)
// [number, number]
```

## Refinements (Validation)

```typescript
// Built-in refinements for strings
const Email = Schema.String.pipe(
  Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)
)

const NonEmpty = Schema.String.pipe(Schema.nonEmptyString())
const MinLength = Schema.String.pipe(Schema.minLength(3))
const MaxLength = Schema.String.pipe(Schema.maxLength(100))
const TrimmedString = Schema.String.pipe(Schema.trimmed())

// Built-in refinements for numbers
const Positive = Schema.Number.pipe(Schema.positive())
const NonNegative = Schema.Number.pipe(Schema.nonNegative())
const Integer = Schema.Number.pipe(Schema.int())
const Between = Schema.Number.pipe(Schema.between(1, 100))

// Custom refinement
const AdultAge = Schema.Number.pipe(
  Schema.filter((age) => age >= 18, {
    message: () => "Must be 18 or older"
  })
)
```

## Transformations

```typescript
// String to Number
const NumberFromString = Schema.NumberFromString
// Decodes: "42" -> 42
// Encodes: 42 -> "42"

// Date transformations
const DateFromString = Schema.DateFromString
// Decodes: "2024-01-15" -> Date

// Custom transformation
const Trimmed = Schema.transform(
  Schema.String,  // From
  Schema.String,  // To
  {
    decode: (s) => s.trim(),
    encode: (s) => s
  }
)

// With validation during transform
const PositiveFromString = Schema.transformOrFail(
  Schema.String,
  Schema.Number,
  {
    decode: (s, _, ast) => {
      const n = parseFloat(s)
      if (isNaN(n)) {
        return ParseResult.fail(new ParseResult.Type(ast, s, "Expected number string"))
      }
      if (n <= 0) {
        return ParseResult.fail(new ParseResult.Type(ast, s, "Expected positive"))
      }
      return ParseResult.succeed(n)
    },
    encode: (n) => ParseResult.succeed(String(n))
  }
)
```

## Decoding and Encoding

### Decode (Parse) - From External Data

```typescript
const User = Schema.Struct({
  id: Schema.String,
  name: Schema.String
})

// Decode unknown data (throws on error)
const user = Schema.decodeUnknownSync(User)({ id: "1", name: "John" })

// Decode with Effect (error in E channel)
const decodeUser = Schema.decodeUnknown(User)
const program = Effect.gen(function* () {
  const user = yield* decodeUser({ id: "1", name: "John" })
  return user
})

// Decode with Either
const result = Schema.decodeUnknownEither(User)(data)
if (Either.isRight(result)) {
  console.log(result.right)  // User
} else {
  console.log(result.left)   // ParseError
}

// Decode with Option (no error details)
const maybeUser = Schema.decodeUnknownOption(User)(data)
```

### Encode - To External Format

```typescript
// Encode to external format
const encoded = Schema.encodeSync(User)(user)

// With Effect
const encodeUser = Schema.encode(User)
const json = yield* encodeUser(user)
```

## Class-based Schemas

```typescript
class User extends Schema.Class<User>("User")({
  id: Schema.String,
  name: Schema.String,
  createdAt: Schema.DateFromSelf
}) {
  // Add methods
  get displayName() {
    return `${this.name} (${this.id})`
  }
  
  // Static factory
  static create(name: string) {
    return new User({
      id: crypto.randomUUID(),
      name,
      createdAt: new Date()
    })
  }
}

// Use like a regular class
const user = new User({ id: "1", name: "John", createdAt: new Date() })
console.log(user.displayName)

// Decode into class instance
const decoded = Schema.decodeUnknownSync(User)({
  id: "1",
  name: "John", 
  createdAt: "2024-01-15T00:00:00.000Z"
})
decoded instanceof User  // true
```

## Tagged Errors with Schema

```typescript
class NotFoundError extends Schema.TaggedError<NotFoundError>()(
  "NotFoundError",
  {
    id: Schema.String,
    resource: Schema.String
  }
) {}

class ValidationError extends Schema.TaggedError<ValidationError>()(
  "ValidationError",
  {
    field: Schema.String,
    message: Schema.String
  }
) {}

// Use in effects
const findUser = (id: string) =>
  Effect.gen(function* () {
    const user = yield* db.query(id)
    if (!user) {
      return yield* new NotFoundError({ id, resource: "User" })
    }
    return user
  })
```

## JSON Schema Generation

```typescript
import { JSONSchema } from "effect"

const User = Schema.Struct({
  id: Schema.String,
  name: Schema.String.pipe(Schema.minLength(1)),
  age: Schema.Number.pipe(Schema.int(), Schema.positive())
})

const jsonSchema = JSONSchema.make(User)
// {
//   type: "object",
//   properties: {
//     id: { type: "string" },
//     name: { type: "string", minLength: 1 },
//     age: { type: "integer", exclusiveMinimum: 0 }
//   },
//   required: ["id", "name", "age"]
// }
```

## Annotations

```typescript
const User = Schema.Struct({
  id: Schema.String.pipe(
    Schema.identifier("UserId"),
    Schema.description("Unique user identifier")
  ),
  email: Schema.String.pipe(
    Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/),
    Schema.description("User email address")
  )
}).pipe(
  Schema.identifier("User"),
  Schema.title("User Schema"),
  Schema.description("Represents a user in the system")
)
```

## Branded Types

```typescript
// Create a branded type
const UserId = Schema.String.pipe(Schema.brand("UserId"))
type UserId = Schema.Schema.Type<typeof UserId>
// string & Brand<"UserId">

// Now you can't accidentally mix user IDs with other strings
const getUser = (id: UserId) => { ... }

// Must decode to get branded type
const userId = Schema.decodeSync(UserId)("123")
getUser(userId)  // OK
getUser("123")   // Type error!
```

## Recursive Schemas

```typescript
interface Category {
  readonly name: string
  readonly subcategories: ReadonlyArray<Category>
}

const Category: Schema.Schema<Category> = Schema.Struct({
  name: Schema.String,
  subcategories: Schema.Array(Schema.suspend(() => Category))
})
```

## Config Integration

```typescript
// Read configuration with Schema validation
const PortConfig = Schema.Config("PORT", Schema.NumberFromString.pipe(
  Schema.int(),
  Schema.between(1, 65535)
))

const program = Effect.gen(function* () {
  const port = yield* PortConfig
  console.log(`Starting on port ${port}`)
})
```

## Common Patterns

### API Response Schema

```typescript
const ApiResponse = <A, I, R>(dataSchema: Schema.Schema<A, I, R>) =>
  Schema.Struct({
    success: Schema.Boolean,
    data: Schema.optional(dataSchema),
    error: Schema.optional(Schema.String),
    timestamp: Schema.DateFromString
  })

const UserResponse = ApiResponse(User)
```

### Form Validation

```typescript
const LoginForm = Schema.Struct({
  email: Schema.String.pipe(
    Schema.nonEmptyString(),
    Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/, {
      message: () => "Invalid email format"
    })
  ),
  password: Schema.String.pipe(
    Schema.minLength(8, { message: () => "Password must be at least 8 characters" })
  )
})

// Validate form data
const validateForm = (data: unknown) =>
  Schema.decodeUnknown(LoginForm)(data).pipe(
    Effect.mapError((e) => formatErrors(e))
  )
```

### Database Row to Domain

```typescript
// Database returns snake_case
const UserRow = Schema.Struct({
  user_id: Schema.String,
  first_name: Schema.String,
  last_name: Schema.String,
  created_at: Schema.DateFromString
})

// Domain uses camelCase
const User = Schema.Struct({
  userId: Schema.String,
  firstName: Schema.String,
  lastName: Schema.String,
  createdAt: Schema.DateFromSelf
})

// Transform between them
const UserFromRow = Schema.transform(
  UserRow,
  User,
  {
    decode: (row) => ({
      userId: row.user_id,
      firstName: row.first_name,
      lastName: row.last_name,
      createdAt: row.created_at
    }),
    encode: (user) => ({
      user_id: user.userId,
      first_name: user.firstName,
      last_name: user.lastName,
      created_at: user.createdAt
    })
  }
)
```
