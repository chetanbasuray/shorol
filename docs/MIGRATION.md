# Migration Guide

- [2.x to 3.x](#2x-to-3x)
- [1.x to 2.x](#1x-to-2x)

## 2.x to 3.x

Version 3.0.0 has two breaking changes. If you never set flags inside a callback such as `group()` or `oneOf()`, never use `unicodeProperty()` there, and never call `backreference()` with a name, no changes are needed.

### Flags set inside a callback apply to the whole pattern

In 2.x, flags set on the builder inside a callback were silently dropped. In 3.x they are added to the parent's flags. This affects `group()`, `namedGroup()`, `nonCapture()`, `or()`, `oneOf()` and all lookaheads and lookbehinds.

```ts
const re = regex()
  .literal("A")
  .group((b) => b.literal("b").ignoreCase());

// 2.x
re.toRegExp(); // /A(b)/
re.matches("ab"); // false

// 3.x
re.toRegExp(); // /A(b)/i
re.matches("ab"); // true
```

JavaScript flags cover the whole pattern, so the flag is not limited to the group it was set in. To keep the 2.x behavior, remove the flag call from the callback.

`unicodeProperty()` sets the `u` flag, so it now works inside a callback. The `u` flag also makes JavaScript reject unnecessary escapes, so a `raw()` pattern elsewhere in the chain may need cleaning up:

```ts
const re = regex()
  .raw("\\-")
  .group((b) => b.unicodeProperty("L"));

// 2.x: /\-(\p{L})/, which did not match Unicode letters
// 3.x: toRegExp() throws "Invalid escape"; use raw("-") or literal("-") instead
```

Flags passed explicitly, as in `toRegExp("g")` or `matches(input, "g")`, still replace all stored flags.

### `backreference(name)` requires a group that is already declared

In 2.x, any non-empty name was accepted. A mistyped name failed later in `toRegExp()`, or, in a pattern with no named groups, silently matched the wrong text. In 3.x, `backreference(name)` throws straight away if the name is invalid or no group with that name has been declared earlier in the chain.

```ts
// 2.x: allowed, and matched the literal text "k<nope>"
regex().backreference("nope");

// 3.x: throws 'backreference("nope") refers to an unknown named group'
```

The group has to come first, so a backreference placed before its group, or inside the group it refers to, also throws:

```ts
// 2.x: allowed
regex()
  .backreference("w")
  .namedGroup("w", (b) => b.word());

// 3.x: declare the group first
regex()
  .namedGroup("w", (b) => b.word())
  .backreference("w");
```

Groups declared through `raw()` count, and callbacks can refer to groups declared earlier in the outer chain. Use the builder passed to the callback, since a separate `regex()` does not know about the outer groups. If you do need a forward reference, write it with `raw("\\k<w>")`, which is not checked.

If your code matches on error messages, the text for an invalid group name changed from "Invalid namedGroup name." to "Invalid group name.", and `backreference("")` now throws that error too.

## 1.x to 2.x

Version 2.0.0 tightened builder validation and changed some output formatting. All five changes below throw at build time in 2.x where 1.x either allowed the call silently or produced a different string. If your code is not hitting one of these paths, no changes are needed.

### `end()` locks the pattern

In 1.x, calling a builder method after `end()` was allowed. In 2.x it throws, since a token added after the end-of-string anchor was already a bug in the pattern.

```ts
// 1.x: allowed
regex().start().literal("a").end().optional();

// 2.x: throws "Cannot add tokens after end() anchor"
```

Flags are exempt, since they are not pattern tokens:

```ts
// 2.x: still allowed
regex().start().literal("a").end().ignoreCase();
```

If you were relying on this, move the quantifier or token before `end()`.

### `repeat()` requires integer bounds

In 1.x, `repeat(min, max)` accepted non-integer numbers and emitted whatever `{min,max}` string resulted. In 2.x, both bounds must be non-negative integers.

```ts
// 1.x: allowed, emitted "{2.5}"
regex().digit().repeat(2.5);

// 2.x: throws "repeat(min, max) requires min to be a non-negative integer"
```

Round or floor your bounds before calling `repeat()`.

### `range()` requires single-code-point bounds

In 1.x, `range(from, to)` accepted multi-character strings and used them as-is. In 2.x, each bound must be exactly one Unicode code point (checked via spread, so a single astral code point like an emoji is one code point and still valid).

```ts
// 1.x: allowed
regex().range("ab", "z");

// 2.x: throws "range(from, to) requires each bound to be exactly one code point"
```

Pass single characters, or build the range from a character class with `anyOf()` instead.

### Character classes are no longer over-wrapped under quantifiers

In 1.x, a character class under a quantifier was wrapped in a non-capturing group even though the group was redundant. In 2.x, the group is only added when actually needed.

```ts
// 1.x output
regex().anyOf("abc").oneOrMore().toString(); // "(?:[abc])+"

// 2.x output
regex().anyOf("abc").oneOrMore().toString(); // "[abc]+"
```

The two patterns are functionally equivalent, so this only matters if your code snapshot-tests the exact pattern string.

### Nested quantifiers are rejected

In 1.x, applying a quantifier to an already-quantified token was allowed, which is one of the shapes that causes catastrophic backtracking (ReDoS). In 2.x it throws.

```ts
// 1.x: allowed, could produce a ReDoS-prone pattern
regex().digit().oneOrMore().oneOrMore();

// 2.x: throws "Cannot apply quantifier to an already-quantified token.
// Use an explicit group if nesting is intentional."
```

If the nesting was intentional, wrap the inner token in an explicit group first:

```ts
regex()
  .nonCapture((b) => b.digit().oneOrMore())
  .oneOrMore();
```
