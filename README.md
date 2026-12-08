# cond

[![tests](https://github.com/bold-minds/cond/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/bold-minds/cond/actions/workflows/test.yaml)
[![coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/clairevnext/d33f0b7f460108b855b5f0799d285a59/raw/coverage.json)](https://github.com/bold-minds/cond/actions/workflows/test.yaml)
[![Go Reference](https://pkg.go.dev/badge/github.com/bold-minds/cond.svg)](https://pkg.go.dev/github.com/bold-minds/cond)
[![License: MIT](https://img.shields.io/github/license/bold-minds/cond)](LICENSE)

Conditional primitives Go leaves out: a typed ternary, a blank-value check, and numeric type predicates.

## Why

Go has no ternary operator and no single call that asks "is this value blank?". Both omissions are deliberate language choices; `cond` fills them with a few small functions and no dependencies outside the standard library.

- `If[T]`, `IsEmpty`, plus the type predicates `IsInt` / `IsFloat` / `IsNumeric`.
- `If` is eager by default; pass a `func() T` as a branch and only the chosen side runs.
- A mistyped `If` branch panics with the actual and expected types instead of returning a silent zero value.

## Install

```bash
go get github.com/bold-minds/cond
```

Requires Go 1.21 or later (see `go.mod`).

## Quick start

```go
package main

import (
	"fmt"

	"github.com/bold-minds/cond"
)

func main() {
	// Typed ternary: pick a value without an if/else block.
	retries := cond.If[int](isProduction(), 5, 1)
	mode := cond.If[string](retries > 3, "high-retry mode", "low-retry mode")
	fmt.Println(retries, mode)

	// Lazy branch: expensive() runs only when the condition selects it.
	cacheMiss := true
	result := cond.If[string](cacheMiss, func() string { return expensive() }, "cached")
	fmt.Println(result)

	// Presence check: whitespace-only string, empty slice, zero number.
	fmt.Println(cond.IsEmpty("   "), cond.IsEmpty([]int{}), cond.IsEmpty(0), cond.IsEmpty("x"))

	// Type predicates.
	fmt.Println(cond.IsInt(42), cond.IsFloat(42), cond.IsNumeric(3.5))
}

func isProduction() bool { return true }
func expensive() string  { return "computed" }
```

Output:

```text
5 high-retry mode
computed
true true true false
true false true
```

## API

### `func If[T any](condition bool, trueVal, falseVal any) T`

Returns `trueVal` if `condition` is true, `falseVal` otherwise. Each branch argument is one of:

- **A `T` (eager):** `cond.If[string](ok, "yes", "no")`.
- **A `func() T` (lazy):** `cond.If[string](ok, func() string { return expensive() }, "fallback")`. Only the chosen branch is called.
- **Untyped `nil`, when `T` is nilable** (pointer, slice, map, chan, func, interface): `cond.If[*User](ok, nil, u)` returns the zero value of `T`. A nil branch for a non-nilable `T` such as `int` panics.

The two branches can mix kinds: one a value, the other a `func() T`.

**Panics** when a branch is none of the above, naming the branch and both types: `cond: type assertion failed for trueVal: got int, want string or func() string`. A mistyped branch is a programming error.

**Cost:** the branches are declared `any`, so a non-constant branch value (a variable, not a literal) is boxed: one allocation per such branch. Constant literals and `func() T` branches do not allocate. In a tight loop over primitives, a plain `if` is cheaper.

### `func IsEmpty(value any) bool`

Reports whether a value is blank: absent, zero, or empty. Returns `true` for:

| Kind | Empty when |
|---|---|
| `nil` | always |
| built-in `int*`/`uint*` (not `uintptr` or named types), `float32`, `float64` | value is `0` |
| `string` | `strings.TrimSpace(s) == ""` |
| `bool` | `false` |
| any slice, array, or map | `len == 0` |
| any pointer or func | the value is nil |

Everything else returns `false`. In particular:

- **Channels are empty only when nil.** `IsEmpty` does not look at a channel's buffer: `IsEmpty(make(chan int, 1))` is `false`, queued values or not.
- **Pointers are never dereferenced.** `IsEmpty(&s)` is `false` even when `s == ""`; the pointer is present. Dereference first to test the pointee: `IsEmpty(*p)`.
- **Structs return `false`,** including `IsEmpty(MyConfig{})`.
- **Named scalar types return `false`.** `IsEmpty(Port(0))` with `type Port int` is `false`; named slice, map, pointer, func and channel types follow the rules above.
- **NaN and ±Inf are not empty**; `-0.0` is (IEEE 754 has `-0.0 == 0.0`).

The common concrete types are matched by a type switch. Other slices, arrays, maps, pointers, funcs and channels go through a `reflect` fallback, so a typed nil pointer of any type (`(*MyStruct)(nil)`) is reported as empty instead of falling into Go's interface-nil trap.

### `func IsInt(value any) bool`

Reports whether the dynamic type of `value` is a built-in integer type: `int`, `int8`–`int64`, `uint`, `uint8`–`uint64`, or `uintptr`. Named types (`type Port uint16`) are not matched.

### `func IsFloat(value any) bool`

Reports whether the dynamic type of `value` is `float32` or `float64`. NaN and ±Inf are floats and return `true`. Named types are not matched.

### `func IsNumeric(value any) bool`

`IsInt || IsFloat`, plus `complex64` and `complex128`. `IsNumeric(true)` and `IsNumeric("42")` are `false`.

## Non-goals and limitations

- **No `Must*` variants.** `If` panics on a mistyped branch; nothing else panics.
- **No struct-field introspection in `IsEmpty`.** If your type needs a blank check, write it for that type.
- **`IsEmpty` is a presence check, not a validator.** "Is this age valid?" needs a real predicate.
- **`If` with a function-typed `T`.** For `If[func() string]`, a plain `func() string` branch is treated as a lazy thunk and called. Wrap the function value in another type if you need to pass it as a direct branch.

## Related bold-minds packages

- [`to`](https://github.com/bold-minds/to): value conversion with fallbacks.
- [`dig`](https://github.com/bold-minds/dig): nested data navigation in one call.
- [`each`](https://github.com/bold-minds/each): find, filter and group over slices.
- [`list`](https://github.com/bold-minds/list): set operations on slices.
- [`txt`](https://github.com/bold-minds/txt): string formatting and manipulation.

## License

MIT. See [LICENSE](LICENSE).
