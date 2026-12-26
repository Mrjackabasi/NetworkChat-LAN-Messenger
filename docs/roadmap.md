# Learning Roadmap

The project is built in 10 stages. Each stage has a clear outcome and is only considered done when it is implemented, tested, and explainable.

## Stage 1 — Networking fundamentals
Client/Server roles, IP (IPv4/IPv6), Port, Endpoint, localhost, LAN/WAN, TCP vs UDP.
**Practice:** `ipconfig`, finding your IPv4 address, `ping 127.0.0.1`.
**Outcome:** Understand how two programs find and talk to each other.

## Stage 2 — Sockets in .NET
`System.Net`, `System.Net.Sockets`, `Socket`, `IPAddress`, `IPEndPoint`, `AddressFamily`, `SocketType`, `ProtocolType`.
**Outcome:** Create an endpoint from an IP and port in code.

## Stage 3 — TCP Server
`Bind()`, `Listen()`, `Accept()`, `Close()`, `Shutdown()`.
**Outcome:** A server that waits for and accepts one connection.

## Stage 4 — TCP Client
`Connect()`, `ConnectAsync()`, `Disconnect()`, handling "server not found" errors.
**Outcome:** A client that connects to the server.

## Stage 5 — Sending & receiving data
Byte arrays, string conversion, Encoding/Decoding, streams, buffers, `Send()`/`Receive()` and async variants.
**Outcome:** Two-way text exchange between server and client.

## Stage 6 — Multiple clients
Managing many sockets, connection management, threading, simultaneous connections, disconnects and network errors.
**Outcome:** A multi-user server.

## Stage 7 — Async programming
Synchronous vs asynchronous, blocking vs non-blocking, `Task`, `async`/`await`, `CancellationToken`, connection lifecycle.
**Outcome:** The multi-client server rewritten as non-blocking async.

## Stage 8 — Message protocol design
Application protocol, message framing, header/body, JSON serialization, partial and oversized messages, detecting message boundaries.
**Outcome:** A defined protocol: private/broadcast messages with sender, receiver, content, timestamp.

## Stage 9 — Advanced features
UDP and broadcast, file transfer, network security, TLS, authentication, heartbeat, timeout, keep-alive, logging, input validation, resource management.
**Outcome:** A robust, secure messenger core.

## Stage 10 — Complete messenger
Online users, private chat, file transfer, chat history in SQL Server, authentication, error management, TLS, and a Windows Forms UI.
**Outcome:** A complete LAN messenger, built and understood layer by layer.

## Rules of the road

- No complete code handed over up front — implement first, review after.
- Every method is understood before it is used.
- A stage is not skipped just because the explanation is finished; it ends with working, tested code.
