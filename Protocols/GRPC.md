# What Is gRPC?

**gRPC** stands for **Google Remote Procedure Call**. It is a framework that allows one application to call a function or method running on another application over a network.

With gRPC, a remote function can be called almost like a local function:

```text
client.GetUser(userID)
```

Behind the scenes, gRPC:

1. Serializes the request.
2. Sends it over the network.
3. Executes the corresponding method on the server.
4. Serializes the response.
5. Sends the response back to the client.
6. Deserializes the response for the client application.

---

# Main Technologies Used by gRPC

gRPC commonly uses the following technologies:

| Technology | Purpose |
|---|---|
| Protocol Buffers | Defines and serializes messages |
| HTTP/2 | Transports requests and responses |
| TLS | Encrypts communication |
| Generated code | Creates client and server interfaces |
| RPC model | Allows remote methods to be called like local methods |

---

# How gRPC Works

## 1. Define the API

The service and message formats are defined in a `.proto` file.

```proto
syntax = "proto3";

package user;

service UserService {
  rpc GetUser(GetUserRequest) returns (User);
}

message GetUserRequest {
  int32 id = 1;
}

message User {
  int32 id = 1;
  string name = 2;
  string email = 3;
}
```

This file defines:

- A service named `UserService`
- A method named `GetUser`
- The request message
- The response message

The `.proto` file acts as a strict contract between the client and server.

## 2. Generate Client and Server Code

The Protocol Buffer compiler, commonly called `protoc`, generates code for the chosen programming language.

Supported languages include:

- Go
- Java
- Python
- C#
- C++
- Kotlin
- Ruby
- PHP
- JavaScript
- Rust

Generated code commonly includes:

- Message classes
- Client stubs
- Server interfaces
- Serialization and deserialization logic

## 3. Implement the Server

The server implements the generated service interface.

Example:

```python
class UserService(UserServiceServicer):
    def GetUser(self, request, context):
        return User(
            id=request.id,
            name="Suraj",
            email="suraj@example.com"
        )
```

The server starts listening on a port, such as:

```text
localhost:50051
```

## 4. Call the Service from the Client

The client creates a connection and uses the generated stub.

```python
channel = grpc.insecure_channel("localhost:50051")
client = UserServiceStub(channel)

response = client.GetUser(
    GetUserRequest(id=1)
)

print(response.name)
```

Although `GetUser()` looks like a local function, the request is sent to a remote server.

---

# gRPC Request Flow

```text
Client application
        |
        v
Generated client stub
        |
        v
Serialize request using Protocol Buffers
        |
        v
Send request using HTTP/2
        |
        v
gRPC server
        |
        v
Deserialize request
        |
        v
Execute server method
        |
        v
Serialize response
        |
        v
Send response using HTTP/2
        |
        v
Client deserializes response
        |
        v
Client application receives result
```

---

# Protocol Stack

A typical gRPC stack looks like this:

```text
Application
    ↓
gRPC
    ↓
Protocol Buffers
    ↓
HTTP/2
    ↓
TCP
    ↓
IP
    ↓
Ethernet / Wi-Fi / Fiber
```

When TLS is enabled:

```text
Application
    ↓
gRPC
    ↓
Protocol Buffers
    ↓
HTTP/2 over TLS
    ↓
TCP
    ↓
IP
```

---

# Types of gRPC Communication

## 1. Unary RPC

One request produces one response.

```proto
rpc GetUser(GetUserRequest) returns (User);
```

Flow:

```text
Client request → Server response
```

This is similar to a traditional REST API request.

## 2. Server Streaming

The client sends one request, and the server returns multiple responses.

```proto
rpc ListUsers(ListUsersRequest) returns (stream User);
```

Flow:

```text
Client request
        ↓
Server response 1
Server response 2
Server response 3
```

Useful for:

- Live updates
- Log streaming
- Large result sets
- Notifications

## 3. Client Streaming

The client sends multiple messages, and the server returns one response.

```proto
rpc UploadFile(stream FileChunk) returns (UploadResult);
```

Flow:

```text
Client message 1
Client message 2
Client message 3
        ↓
Server response
```

Useful for:

- File uploads
- Sensor data
- Batch processing

## 4. Bidirectional Streaming

Both client and server can send multiple messages independently.

```proto
rpc Chat(stream ChatMessage) returns (stream ChatMessage);
```

Flow:

```text
Client message ↔ Server message
Client message ↔ Server message
Client message ↔ Server message
```

Useful for:

- Chat applications
- Real-time collaboration
- Multiplayer systems
- Real-time event processing

---

# gRPC Compared with Other Protocols

## Comparison Table

| Feature | gRPC | REST/HTTP | Raw TCP | UDP | WebSocket | SOAP |
|---|---|---|---|---|---|---|
| Communication model | Remote procedure calls | Resources and HTTP operations | Byte stream | Datagrams | Persistent two-way communication | XML-based web services |
| Common transport | HTTP/2 | HTTP/1.1 or HTTP/2 | TCP | UDP | TCP, usually HTTP upgrade | HTTP |
| Data format | Protocol Buffers | Usually JSON | Application-defined | Application-defined | Application-defined | XML |
| Strong typing | Yes | Optional | No built-in type system | No built-in type system | No built-in type system | Yes, through XML schemas |
| Code generation | Built in | Optional | Usually manual | Usually manual | Usually manual | Common |
| Reliability | Provided by HTTP/2 and TCP | Provided by HTTP and TCP | Built into TCP | Not built in | Usually provided by TCP | Usually provided by HTTP/TCP |
| Streaming | Unary and streaming RPCs | Limited or application-specific | Easy to implement | Easy but unreliable | Excellent | Limited |
| Browser support | Limited directly; gRPC-Web is used | Excellent | Not directly supported | Not directly supported | Excellent | Good |
| Human readability | Low | High | Depends on format | Depends on format | Depends on format | Medium |
| Performance | High | Moderate | Very high, but more development work | Very high, but unreliable | High | Lower due to XML overhead |
| Best use case | Internal service-to-service APIs | Public APIs and web applications | Custom high-performance systems | Real-time or loss-tolerant traffic | Real-time browser communication | Enterprise integrations |

---

# gRPC vs REST

## REST

REST usually uses HTTP methods and JSON:

```http
GET /users/1 HTTP/1.1
Host: api.example.com
```

Response:

```json
{
  "id": 1,
  "name": "Suraj",
  "email": "suraj@example.com"
}
```

## gRPC

gRPC uses a defined RPC method:

```proto
rpc GetUser(GetUserRequest) returns (User);
```

The request and response are binary Protocol Buffer messages.

## Differences

| Feature | gRPC | REST |
|---|---|---|
| API style | Method-oriented | Resource-oriented |
| Data format | Binary Protobuf | Usually JSON |
| Performance | Usually faster and smaller | Usually more verbose |
| API contract | Required `.proto` definition | Often optional |
| Streaming | Built in | Less standardized |
| Browser compatibility | Limited without gRPC-Web | Excellent |
| Debugging | Requires special tools | Easy with browser and `curl` |
| Public API usability | More complex for consumers | Usually easier |

### When to choose gRPC

Use gRPC when:

- Services communicate internally
- Low latency is important
- Multiple programming languages are used
- Strong API contracts are required
- Streaming is needed
- Efficient serialization is important

### When to choose REST

Use REST when:

- Building a public API
- Supporting browser clients directly
- Human-readable messages are useful
- Simple integration is important
- HTTP tooling and caching are important

---

# gRPC vs Raw TCP

TCP provides a reliable byte stream, but it does not define:

- Message structure
- Service methods
- Serialization
- Authentication
- Error formats
- Code generation
- Request routing

With raw TCP, developers must design these features themselves.

```text
Application message
        ↓
Custom protocol
        ↓
TCP
        ↓
IP
```

With gRPC:

```text
Generated service
        ↓
Protocol Buffers
        ↓
HTTP/2
        ↓
TCP
        ↓
IP
```

## Advantages of Raw TCP

- Maximum control
- Potentially lower overhead
- Suitable for custom protocols
- Useful for specialized systems

## Advantages of gRPC

- Faster development
- Standard message format
- Strong typing
- Automatic code generation
- Built-in streaming
- Standardized error handling

gRPC generally uses TCP underneath, so it does not replace TCP. It builds a higher-level communication framework on top of it.

---

# gRPC vs UDP

UDP provides a lightweight, connectionless way to send datagrams.

UDP does not guarantee:

- Delivery
- Ordering
- Duplicate prevention
- Congestion control
- Connection management

UDP is commonly used for:

- DNS
- Voice and video
- Online games
- Broadcast and multicast
- Time-sensitive applications

Standard gRPC traditionally runs over HTTP/2 and TCP, not directly over UDP.

However, **gRPC over HTTP/3** can use **QUIC**, which runs over UDP:

```text
gRPC
  ↓
HTTP/3
  ↓
QUIC
  ↓
UDP
  ↓
IP
```

QUIC provides reliability, encryption, multiplexing, and congestion control above UDP.

---

# gRPC vs WebSocket

WebSocket provides a persistent, full-duplex connection between a client and server.

It is especially useful for browser-based applications:

```text
Client ↔ Persistent WebSocket connection ↔ Server
```

## WebSocket Advantages

- Excellent browser support
- Good for real-time communication
- Flexible message format
- Bidirectional communication

## gRPC Advantages

- Strong API contracts
- Automatic code generation
- Protobuf serialization
- Unary and streaming communication
- Standardized RPC model
- Good support for microservices

## Typical Usage

| Requirement | Better Choice |
|---|---|
| Browser chat application | WebSocket |
| Internal microservice communication | gRPC |
| Strongly typed service API | gRPC |
| Real-time browser notifications | WebSocket |
| Cross-language backend services | gRPC |

---

# gRPC vs SOAP

SOAP is an XML-based protocol commonly used in enterprise systems.

SOAP provides features such as:

- XML messages
- Formal service contracts
- Enterprise security extensions
- Transaction support
- Extensive standards

## gRPC Advantages over SOAP

- Smaller messages
- Faster serialization
- Lower bandwidth usage
- Easier code generation
- Better streaming support
- Simpler service definitions

## SOAP Advantages over gRPC

- Mature enterprise ecosystem
- Extensive WS-* standards
- Strong support in some legacy systems
- Formal XML-based contracts
- Common in older financial and government systems

---

# Benefits of gRPC

## High Performance

Protocol Buffers are compact binary messages, usually smaller and faster than JSON.

## Strong Contracts

The `.proto` file clearly defines:

- Available services
- Method names
- Request types
- Response types
- Field types

## Automatic Code Generation

Client and server code can be generated for many programming languages.

## Streaming Support

gRPC supports:

- Unary calls
- Server streaming
- Client streaming
- Bidirectional streaming

## HTTP/2 Features

HTTP/2 provides:

- Multiplexing
- Header compression
- Persistent connections
- Full-duplex communication
- Efficient streaming

## Built-in RPC Features

gRPC supports:

- Deadlines
- Timeouts
- Metadata
- Authentication
- Interceptors
- Standard status codes
- Load balancing
- Retry policies

---

# Limitations of gRPC

## Limited Direct Browser Support

Standard browser applications cannot always use normal gRPC directly. They commonly use:

- gRPC-Web
- A REST gateway
- A backend-for-frontend service

## Less Human-Readable

Protobuf messages are binary, so they are not as easy to inspect as JSON.

## More Complex Public API Integration

Consumers may need generated client libraries or special tooling.

## HTTP/2 Dependency

gRPC works best when the network infrastructure properly supports HTTP/2.

## Large Message Handling

Large payloads may require careful configuration of:

- Message size limits
- Timeouts
- Streaming
- Memory usage

---

# gRPC Error Handling

gRPC uses standardized status codes.

Common codes include:

| Status Code | Meaning |
|---|---|
| `OK` | Request succeeded |
| `INVALID_ARGUMENT` | Invalid input |
| `NOT_FOUND` | Resource was not found |
| `UNAUTHENTICATED` | Authentication failed or is missing |
| `PERMISSION_DENIED` | Access is not allowed |
| `DEADLINE_EXCEEDED` | Request timed out |
| `UNAVAILABLE` | Service is temporarily unavailable |
| `INTERNAL` | Internal server error |

A client can specify a deadline:

```text
Call GetUser and wait no longer than 3 seconds.
```

If the server does not respond within that time, the client receives a timeout error.

---

# gRPC Security

gRPC commonly uses TLS:

```text
Client ─── Encrypted HTTP/2 connection ─── Server
```

It can also support mutual TLS, where both client and server verify each other.

Authentication can use:

- TLS certificates
- OAuth 2.0 tokens
- JWT tokens
- API keys
- Custom metadata

Example metadata:

```text
authorization: Bearer <token>
x-request-id: abc123
```

---

# Typical gRPC Architecture

```text
┌────────────────────┐
│   Client Service   │
│  Generated Stub    │
└─────────┬──────────┘
          │
          │ HTTP/2 + Protobuf
          │
┌─────────▼──────────┐
│   gRPC Server      │
│ Service Handler    │
└─────────┬──────────┘
          │
┌─────────▼──────────┐
│ Database / APIs    │
└────────────────────┘
```

---

# When Should You Use gRPC?

Use gRPC when you need:

- Fast internal service communication
- Microservice-to-microservice APIs
- Strongly typed interfaces
- Automatic client generation
- Multiple programming language support
- Streaming
- Low latency
- Efficient binary serialization

# When Should You Use REST?

Use REST when you need:

- A public web API
- Direct browser compatibility
- Simple integration
- Human-readable JSON
- Easy testing with browser tools or `curl`
- Broad third-party client support

# When Should You Use WebSocket?

Use WebSocket when you need:

- Real-time browser communication
- Chat
- Live notifications
- Multiplayer features
- Continuous bidirectional messaging

# When Should You Use Raw TCP or UDP?

Use raw TCP or UDP when:

- You are developing a specialized protocol
- You require maximum control
- You need extremely low-level networking
- You are building latency-sensitive systems
- Your application can handle reliability and message framing itself

---

# Summary

gRPC is a high-performance framework for calling remote services using strongly typed contracts.

Its typical stack is:

```text
Application
    ↓
gRPC
    ↓
Protocol Buffers
    ↓
HTTP/2
    ↓
TCP
    ↓
IP
```

The main difference from traditional approaches is that gRPC provides a complete RPC framework with:

- Strong service definitions
- Binary serialization
- Automatic code generation
- HTTP/2 transport
- Streaming
- Deadlines and status codes
- Authentication support

A simple rule is:

```text
gRPC is usually best for internal service-to-service communication.
REST is usually best for public and browser-facing APIs.
WebSocket is usually best for real-time browser communication.
Raw TCP or UDP is best when building a highly specialized networking system.
```