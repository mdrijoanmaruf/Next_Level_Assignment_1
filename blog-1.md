# Why `unknown` is Safer than `any` in TypeScript

If you've used TypeScript for a while, you've probably typed `any` just to shut up the compiler. I get it — it works. But it's basically telling TypeScript "stop checking this, I know what I'm doing." And most of the time... we don't.

---

## The `any` Problem

When a value is `any`, TypeScript lets you do *anything* with it — call methods, access properties, pass it anywhere. No warnings. No errors. Until it blows up in production.

```typescript
function handleData(data: any) {
    console.log(data.user.name); // TypeScript is fine with this
                                 // Runtime? Maybe a crash.
}
```

The real danger is that `any` spreads. Once one thing is `any`, everything touching it becomes `any` too.

---

## `unknown` Forces You to Be Honest

`unknown` can hold any value — just like `any`. But you **can't use it** until you prove what it actually is. TypeScript won't let you.

```typescript
function handleData(data: unknown) {
    console.log(data.user.name); // ❌ Compile error — good!

    if (typeof data === "object" && data !== null && "user" in data) {
        // Now TypeScript trusts you
        console.log((data as { user: { name: string } }).user.name); // ✅
    }
}
```

That proof step is called **type narrowing** — and it's the whole point.

---

## Type Narrowing

Narrowing is just runtime checks that TypeScript understands. It watches your `if` statements and adjusts the type inside each branch.

**`typeof`** — for primitives:

```typescript
function checkType(value: string | number): "String" | "Number" {
    if (typeof value === "string") return "String"; // value is string here
    return "Number";                                // value is number here
}
```

**`instanceof`** — for class instances:

```typescript
function formatError(error: unknown): string {
    if (error instanceof Error) return error.message; // Error here
    return String(error);
}
```

**`in`** — for object shapes:

```typescript
function makeSound(animal: { meow(): void } | { bark(): void }) {
    if ("meow" in animal) {
        animal.meow(); // Cat
    } else {
        animal.bark(); // Dog
    }
}
```

**Custom type guard** — when the shape is complex:

```typescript
interface ApiUser { id: number; name: string }

function isApiUser(val: unknown): val is ApiUser {
    return typeof val === "object" && val !== null &&
           typeof (val as ApiUser).id === "number";
}

function process(data: unknown) {
    if (isApiUser(data)) {
        console.log(data.name); // ✅ Safe
    }
}
```

---

## Simple Rule

Use `unknown` whenever data comes from outside your control — API responses, `JSON.parse`, user input. Then narrow it before using it. Use `any` only as a last resort, and treat it like tech debt.

`any` = "trust me"  
`unknown` = "let me prove it"

TypeScript was built for the second one.
