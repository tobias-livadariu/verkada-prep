# WebSockets and live visit status

WebSocket is a persistent, bidirectional connection established through an opening handshake. The client and server can both send messages while the socket is open. Use HTTP for creating a visit and fetching its snapshot. Use the socket to let a screen know when a decision changes. WebSockets preserve message order within one connection, while a reconnect may have missed updates. [MDN WebSockets](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

## A client that can recover

1. Authenticate the connection, check its browser origin where applicable, and authorize each subscription for the requested site and visit. Scope messages to the recipient. Treat browser session expiry as a reason to reauthorize or close.
2. Subscribe and buffer events while fetching an HTTP snapshot. Apply only updates newer than the snapshot. A committed per-visit version lets the client ignore duplicates and refetch when it sees a gap. If messages are simple invalidation signals, refetch instead of applying their contents.
3. On disconnect, show that the last state may be stale. Reconnect with capped exponential backoff and jitter. Repeat the subscribe-and-snapshot sequence.
4. Bound message sizes and queued writes per connection. Close slow connections when they cannot keep up and let them resync after reconnect. Avoid having several goroutines write the same socket unless the library explicitly supports it.

Example event for a fictional authorized client:

```json
{"type":"visit.updated","visitId":"visit-demo-7","version":4,"state":"pending_review"}
```

A Go service can own persistent sockets directly or push updates through a managed service. In AWS API Gateway WebSocket APIs, routes can handle connect, disconnect, and messages, and the backend can send data to connected clients. Study connection identity, subscription state, and cleanup even if the gateway owns the socket. This is an AWS option, and the team's architecture was unspecified. [AWS WebSocket API overview](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)

## Exercise

Disconnect the client after its snapshot. Approve the visit, reconnect, and verify the client recovers from HTTP. Repeat with a duplicate and a stale event. Compare the resulting design with short-interval polling or Server-Sent Events for a dashboard that only receives updates. [MDN Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
