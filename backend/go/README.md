# Go for backend work

Start here. Aim to read a Go service, change a handler, add a regression test, and explain what happens when two requests arrive together.

## First three sessions

1. Work through packages, functions, structs, slices, maps, methods, and interfaces in the [Tour of Go](https://go.dev/tour/). Model a fictional visitor request as a struct and write a pure function returning an approval decision.
2. Add table-driven tests for a routine visit, screening review, and a closed site. Wrap errors with context and use `errors.Is` to preserve the reason across package boundaries. [Go module tutorial](https://go.dev/doc/tutorial/create-module) · [Working with errors](https://go.dev/blog/go1.13-errors)
3. Build the [HTTP lab](services.md). Then study [cancellation and shared state](../concurrency/README.md) and start the [capstone](capstone.md).

## Toolchain

Install Go using the official instructions and run `go version`. Use a current stable version for study, with Go 1.22 or newer for the HTTP routing examples. A **module** is the dependency and versioning unit defined by `go.mod`. A **package** groups same-directory Go files and provides the usual import boundary. `go.sum` records dependency checksums.

```sh
mkdir visitor-lab
cd visitor-lab
go mod init example.com/visitor-lab
# Add main.go and main_test.go from the HTTP lab before running the remaining commands.
go fmt ./...
go test ./...
go vet ./...
go run .
```

[Install Go](https://go.dev/doc/install) · [Go tutorials](https://go.dev/doc/tutorial/)

## Language ideas you will use

| Idea | What to try |
| --- | --- |
| Zero values | An `int` starts at zero and a `bool` starts false. A nil slice can be appended to. Initialize a map before writing into it. |
| Slice ownership | Copying a slice value copies a view of a backing array. Mutating existing elements can change what another view sees. Clone before mutating when a caller owns the original. |
| Map lookup | Use `value, ok := m[key]` when a missing key and a stored zero value carry different meanings. Map iteration order is unspecified. |
| Methods and pointers | A value receiver receives a copy. Use a pointer receiver for methods that mutate the original struct or for types containing a mutex. Keep model structs small and ordinary. |
| Interfaces | A type satisfies an interface through its method set. Define a small interface at the point of use when there are real alternate implementations, such as a production store and a test fake. |
| Errors | Return errors as values, check them early, and wrap with `fmt.Errorf("load visit: %w", err)` when preserving the cause. Use `errors.As` for a typed error. |
| Defer | `defer` runs at the end of the surrounding function. Place cleanup near acquisition. Call a derived context's cancel function and close a response body or database rows after a successful open. |
| JSON | Export fields for encoding. Use a pointer field when omission must be distinguishable from an explicit zero value and decide how to handle JSON `null` if that distinction matters. Unexported fields stay internal. |

[Go language specification](https://go.dev/ref/spec) · [Effective Go](https://go.dev/doc/effective_go)

## Read an unfamiliar service

Start from the executable package and find how it registers an HTTP route. Follow that handler into the domain function, store, and any outbound client. At each hop, ask who owns the data, which errors become HTTP statuses, and where the context's deadline is applied. Use `go test ./...` to establish a baseline and `go test -run TestPreviewRoute -v` to focus on one path. If the work is performance-sensitive, record a baseline and profile before changing concurrency or allocations. [Go diagnostics](https://go.dev/doc/diagnostics)

## Review prompts

- Why does changing a struct passed by value fail to update the caller while changing an element through a copied slice may update it?
- When should a valid `pending_review` decision be represented as a normal result?
- Can your service tests run with a fake store? What would a real database test catch that the fake cannot?
- Design a test for two callers approving one request. Identify the exact write that must be atomic.

Continue with [HTTP services, testing, and profiling](services.md).
