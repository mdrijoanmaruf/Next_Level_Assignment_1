# Assignment 1 — TypeScript

## File Structure

```
├── solutions.ts   — All 7 coding solutions
├── blog-1.md      — Blog: any vs unknown & type narrowing
├── blog-2.md      — Blog: Pick & Omit utility types (DRY principle)
└── README.md
```

---

## Coding Solutions (`solutions.ts`)

| # | Function / Class | Description |
|---|---|---|
| 1 | `filterEvenNumbers` | Filters an array to return only even numbers |
| 2 | `reverseString` | Returns the reversed version of a string |
| 3 | `StringOrNumber` / `checkType` | Union type with type-guard function |
| 4 | `getProperty` | Generic function to safely access an object property by key |
| 5 | `Book` / `toggleReadStatus` | Interface + function that adds `isRead: true` to a book object |
| 6 | `Person` / `Student` | Class inheritance with a `getDetails()` method |
| 7 | `getIntersection` | Returns elements common to both input arrays |

---

## Blog Posts

### blog-1.md — `any` vs `unknown` and Type Narrowing

Covers why `any` is a type-safety hole, how `unknown` forces you to prove a value's shape before using it, and the type-narrowing techniques (`typeof`, `instanceof`, `in`, custom type guards) that make `unknown` practical.

### blog-2.md — `Pick` and `Omit` for DRY TypeScript

Covers how TypeScript's built-in `Pick<T, K>` and `Omit<T, K>` utility types let you derive specialized interfaces from a single master interface, eliminating copy-paste duplication and keeping types automatically in sync when the master changes.
