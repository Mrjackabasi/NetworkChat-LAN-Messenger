# Project Overview & Architecture

## What is NetworkChat?

NetworkChat is a LAN messenger built directly on TCP sockets in .NET. A central **Chat Server** listens for incoming connections; each **Client** connects to the server, and all communication flows through it. This mirrors how real messaging systems work at their core, stripped down to the fundamentals so every mechanism is visible.

## Why build it this way?

Most chat tutorials hide the networking behind a framework. This project deliberately does the opposite:

- Raw `Socket` / `TcpListener` / `TcpClient` instead of SignalR or a chat SDK
- A hand-designed message protocol instead of a ready-made one
- Manual connection and concurrency management instead of a hosting framework

The result is a project that teaches networking, protocol design, and async programming at the level a backend engineer actually needs.

## Architecture (target)

```
NetworkChat
├── Chat.Server          → Entry point: starts the server
│   ├── Server           → Listens for and accepts connections
│   ├── ClientHandler    → Handles one connected client (per connection)
│   └── ConnectionManager→ Tracks online users and routes messages
├── Chat.Client          → Entry point: connects and chats
└── Chat.Protocol        → Shared message format (framing + JSON)
```

### Responsibilities

- **Server** — Binds to an endpoint (`IP:Port`), listens, and accepts clients in a loop.
- **ClientHandler** — One handler per connection: reads messages, forwards them, detects disconnects.
- **ConnectionManager** — Registry of online users; routes private vs. broadcast messages.
- **Protocol** — Defines how a message is framed on the TCP stream (TCP is a stream, not messages) and serialized as JSON: type, sender, receiver, content, timestamp.

## Key design decisions

1. **TCP first, UDP later.** Chat needs reliable, ordered delivery — that's TCP. UDP is explored separately for broadcast/discovery concepts.
2. **Async from stage 7.** The server starts synchronous for clarity, then is rewritten with `async`/`await` so one thread isn't blocked per client.
3. **Protocol before features.** Framing and message format are designed before adding file transfer or history, so features plug into a stable contract.
4. **Security last, but planned.** TLS (`SslStream` over TCP) and authentication come in the advanced stage, on top of a working system.

## Level & prerequisites

**Intermediate → Advanced.** Assumes comfortable C# (classes, interfaces, collections, exceptions) and basic OOP. Networking, sockets, and concurrency are learned inside the project, stage by stage.
