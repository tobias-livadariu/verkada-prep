# Concurrency in Go

Concurrency is managing work whose lifetimes overlap. Parallelism is executing work simultaneously. A goroutine is a task scheduled by Go, and every goroutine should have an owner and an exit condition.

| Primitive | Use it for | Common mistake |
| --- | --- | --- |
| `sync.Mutex` | Guard shared state or an invariant across several fields. | Reading a map without the same lock that protects writes, or holding the lock during network I/O. |
| Channel | Transfer work or signal completion. A buffer provides bounded slack. | Assuming a buffer prevents overload, closing from the receiving side, or blocking forever after a caller exits. |
| `sync.WaitGroup` | Join a group of workers. | Calling `Add` from inside the worker while another goroutine is already waiting. |
| `context.Context` | Propagate request cancellation and deadlines to dependent work. | Returning from a handler while a goroutine continues waiting to send its result. |
| Bounded worker pool | Limit concurrent jobs and resource usage. | Spawning a goroutine for every item in an unbounded queue or retrying immediately during overload. |

[Go pipelines and cancellation](https://go.dev/blog/pipelines) · [sync](https://pkg.go.dev/sync) · [context](https://pkg.go.dev/context)

## Practice a cancellable wait

When a send can outlast its consumer, give it a cancellation path. The following function returns whether it could enqueue a visit ID before cancellation. If the send and cancellation are simultaneously ready, Go can select either case. Consumers should still tolerate a canceled caller and duplicate work.

```go
func enqueue(ctx context.Context, jobs chan<- string, visitID string) error {
	select {
	case jobs <- visitID:
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}
```

A cancellation context is a signal. It cannot stop a function that never checks it. Use context-aware library operations when spending time on network or database calls. If work must survive a caller disconnect, write a durable job intent and let a service-owned worker claim it. [Go context](https://pkg.go.dev/context)

## Practice an atomic decision

Write an in-memory store for visits. Place the version check, state transition, and update under one mutex. In a test, start two reviewers together using a closed start channel. Join both, assert one success and one conflict, and run `go test -race -count=20 ./...`. A race detector can catch unsafe memory access on paths the test exercises. The success/conflict assertion catches a logical bug even when every memory access is synchronized. A mutex is local to one process. Move the invariant into a [database transaction](../databases/README.md) when running multiple replicas. [Race detector](https://go.dev/doc/articles/race_detector)
