# NetworkChat — LAN Messenger

A network chat application built from scratch with **Socket Programming in .NET**.

One **Chat Server** and multiple **Clients** communicate over TCP on a local network (LAN). The project is built step by step, starting from raw sockets and growing into a complete multi-user messenger — no chat frameworks, no shortcuts: every layer (connection, messaging, protocol, concurrency) is implemented and understood by hand.

## 🎯 What this project does

- A TCP server that accepts and manages multiple simultaneous client connections
- Clients that connect, send, and receive messages in real time
- Private and broadcast messaging between online users
- A custom application-level message protocol (framing + JSON) on top of the raw TCP stream
- Graceful handling of disconnects, errors, and reconnections
- (Final stage) File transfer, chat history in SQL Server, authentication, and a desktop UI

## 🧭 Roadmap

| Stage | Topic | Outcome |
|---|---|---|
| 1 | Networking fundamentals | Client/Server, IP, Port, Endpoint |
| 2 | Sockets in .NET | `System.Net.Sockets`, `IPAddress`, `IPEndPoint` |
| 3 | TCP Server | `Bind`, `Listen`, `Accept` |
| 4 | TCP Client | `Connect`, error handling |
| 5 | Sending & receiving data | Byte arrays, Encoding, streams, buffers |
| 6 | Multiple clients | Connection management, threading |
| 7 | Async programming | `async`/`await`, non-blocking server, `CancellationToken` |
| 8 | Message protocol design | Framing, header/body, JSON serialization |
| 9 | Advanced features | UDP, file transfer, TLS, heartbeat, logging |
| 10 | Complete messenger | Online users, private chat, history, UI |

## 📈 Level

**Intermediate → Advanced (learning project).**

This is not a beginner CRUD app. It sits at the intersection of backend development, networking, and concurrency:

- Requires solid C# and OOP foundations
- Introduces real networking concepts (TCP/IP, endpoints, streams)
- Demands careful thinking about concurrency, async lifecycles, and protocol design
- Ends with production-style concerns: security (TLS), persistence, and error resilience

Each stage is implemented, tested, and reviewed before moving to the next — the goal is not just a working messenger, but a deep understanding of how networked software actually works under the hood.

## 🛠️ Tech stack

- **Language:** C#
- **Platform:** .NET 8+
- **Networking:** `System.Net` · `System.Net.Sockets` · TCP (UDP in later stages)
- **Concurrency:** `async`/`await` · `Task` · `CancellationToken`
- **Data:** JSON message protocol · SQL Server (final stage)
- **UI (final stage):** Windows Forms

## 📚 Documentation

Detailed documentation lives in the [`docs/`](docs/) folder:

- [Project overview & architecture](docs/overview.md)
- [Learning roadmap](docs/roadmap.md)

## 👤 Author

**Hossein Abasian** — Backend developer exploring software architecture, DDD, Clean Architecture, socket programming, and concurrency in .NET.
