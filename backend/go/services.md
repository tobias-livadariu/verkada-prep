# Go HTTP services, testing, and performance

An HTTP handler translates between the wire format and the domain. Keep input validation and status codes at the boundary. Put the decision rule in a function or service you can test directly. For a database or downstream call, pass `r.Context()` so cancellation can propagate. [net/http](https://pkg.go.dev/net/http) · [context](https://pkg.go.dev/context)

## Lab: preview a fictional visitor decision

Paste the following into `main.go` inside the [study module](README.md). This endpoint only previews a synthetic decision. It has no database or side effects.

```go
package main

import (
	"encoding/json"
	"io"
	"log"
	"net/http"
	"time"
)

type visitInput struct {
	Purpose string `json:"purpose"`
}

type decision struct {
	State string `json:"state"`
}

func preview(purpose string) (decision, bool) {
	switch purpose {
	case "delivery":
		return decision{State: "approved"}, true
	case "contractor":
		return decision{State: "pending_review"}, true
	default:
		return decision{}, false
	}
}

func router() http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("POST /visits/preview", func(w http.ResponseWriter, r *http.Request) {
		r.Body = http.MaxBytesReader(w, r.Body, 4096)
		decoder := json.NewDecoder(r.Body)
		decoder.DisallowUnknownFields()

		var input visitInput
		if err := decoder.Decode(&input); err != nil {
			http.Error(w, "invalid input", http.StatusBadRequest)
			return
		}
		if err := decoder.Decode(new(any)); err != io.EOF {
			http.Error(w, "send one JSON object", http.StatusBadRequest)
			return
		}

		result, ok := preview(input.Purpose)
		if !ok {
			http.Error(w, "unknown purpose", http.StatusBadRequest)
			return
		}

		w.Header().Set("Content-Type", "application/json")
		if err := json.NewEncoder(w).Encode(result); err != nil {
			log.Printf("write preview response: %v", err)
		}
	})
	return mux
}

func main() {
	server := http.Server{
		Addr:              "127.0.0.1:8080",
		Handler:           router(),
		ReadHeaderTimeout: 3 * time.Second,
		ReadTimeout:       5 * time.Second,
		WriteTimeout:      5 * time.Second,
		IdleTimeout:       30 * time.Second,
	}
	log.Fatal(server.ListenAndServe())
}
```

Paste into `main_test.go` and run `go test -v ./...`.

```go
package main

import (
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)

func TestPreviewRoute(t *testing.T) {
	tests := []struct {
		name       string
		body       string
		wantStatus int
		wantState  string
	}{
		{"routine delivery", `{"purpose":"delivery"}`, http.StatusOK, "approved"},
		{"staff review", `{"purpose":"contractor"}`, http.StatusOK, "pending_review"},
		{"unknown purpose", `{"purpose":"unknown"}`, http.StatusBadRequest, ""},
		{"unknown field", `{"purpose":"delivery","extra":1}`, http.StatusBadRequest, ""},
		{"trailing JSON", `{"purpose":"delivery"} {}`, http.StatusBadRequest, ""},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			request := httptest.NewRequest(http.MethodPost, "/visits/preview", strings.NewReader(tt.body))
			response := httptest.NewRecorder()
			router().ServeHTTP(response, request)

			if response.Code != tt.wantStatus {
				t.Fatalf("status = %d, want %d", response.Code, tt.wantStatus)
			}
			if tt.wantState == "" {
				return
			}
			var got decision
			if err := json.NewDecoder(response.Body).Decode(&got); err != nil {
				t.Fatal(err)
			}
			if got.State != tt.wantState {
				t.Errorf("state = %q, want %q", got.State, tt.wantState)
			}
		})
	}
}
```

Run the server with `go run .`, then send a request from another terminal.

```sh
curl -i http://127.0.0.1:8080/visits/preview \
  -H 'Content-Type: application/json' \
  --data '{"purpose":"contractor"}'
```

Expected result is HTTP 200 with `{"state":"pending_review"}`. Add cases for malformed JSON, a body over the size limit, and the wrong method (HTTP 405). [httptest](https://pkg.go.dev/net/http/httptest)

## From the lab to a service

- **Time budgets.** A handler has an overall deadline. Give subcalls a budget within it, cancel derived contexts, and configure a timeout on outbound HTTP clients. For a deployed server, listen for shutdown signals and use `Server.Shutdown` with a bounded context. Track upgraded WebSocket connections separately. [net/http server and client APIs](https://pkg.go.dev/net/http)
- **Persistence.** Use context-aware database methods such as `QueryContext` and put a state transition and outbox insert in one transaction. Integration tests should exercise a real database when checking locks, unique constraints, and rollbacks. [Go database transactions](https://go.dev/doc/database/execute-transactions)
- **Tests.** Use table tests for the workflow, handler tests for the JSON contract, and integration tests for storage. Run `go test -race ./...` for exercised concurrent paths. Write a cancellation test that waits on a channel signal instead of a hard-coded sleep.
- **Performance.** Measure latency and errors at representative load. Use p50 and p95 to see ordinary and slow requests, and measure allocations with a benchmark when profiling points to a hot function. Compare repeated runs before drawing conclusions. A slow endpoint could be waiting on SQL or a lock even when CPU usage is low. [Go diagnostics](https://go.dev/doc/diagnostics)
- **Debugging exercise.** Add a benchmark for a pure rule, then run `go test -run '^$' -bench . -benchmem -count=5`. For a sustained benchmark, add `-cpuprofile cpu.out` and inspect it with `go tool pprof cpu.out`. Use synthetic inputs and keep profile artifacts local.
