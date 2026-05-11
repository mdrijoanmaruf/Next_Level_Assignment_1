# `Pick` and `Omit` — Stop Copy-Pasting Your Interfaces

Say you have a `User` interface with 8 fields. Your signup form needs 2 of them. Your public API response needs all of them except the password. So you copy the interface, delete some fields, and call it done.

Now your `User` gets a new field. You update the master — but forget the copies. Now they're out of sync. This is the problem `Pick` and `Omit` solve.

---

## `Pick` — Take Only What You Need

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    passwordHash: string;
    role: "admin" | "editor" | "reader";
    createdAt: Date;
}
```

Instead of making a new interface manually:

```typescript
// ❌ copy-paste — breaks when User changes
interface SignupForm {
    name: string;
    email: string;
}
```

Use `Pick`:

```typescript
// ✅ stays in sync automatically
type SignupForm = Pick<User, "name" | "email">;
```

If you typo a key or it gets renamed, TypeScript catches it immediately.

---

## `Omit` — Exclude What You Don't Want

When you want almost everything *except* a few fields, `Omit` is cleaner than listing every field you want:

```typescript
type PublicUser = Omit<User, "passwordHash">;
// Has: id, name, email, role, createdAt — just not passwordHash
```

```typescript
type AdminView = Omit<User, "passwordHash" | "createdAt">;
```

When `User` gains a new field, `PublicUser` and `AdminView` automatically include it (unless you omit it). No manual updates.

---

## When to Use Which

- **`Pick`** when you want a small subset → list what you *want*
- **`Omit`** when you want almost everything → list what you *don't want*

---

## They Compose Too

```typescript
// Optional fields for a draft form
type UserDraft = Partial<Pick<User, "name" | "email" | "role">>;

// Update payload — id required, rest optional
type UserUpdate = Pick<User, "id"> & Partial<Omit<User, "id" | "createdAt" | "passwordHash">>;
```

---

## The Real Benefit

One master interface. Everything else is derived from it. Change `User` once — TypeScript tells you everywhere that breaks. No hunting through copies. That's what DRY actually looks like in TypeScript.
