# 🔌 03 — API Development

An API (Application Programming Interface) is the bridge between your backend and any client — whether a mobile app, web frontend, or another service. Knowing the different API paradigms and when to use each is a core backend skill.

---

## 📌 API Types Overview

| Type | Protocol | Best For |
|------|----------|----------|
| REST | HTTP/HTTPS | General-purpose APIs, web/mobile apps |
| GraphQL | HTTP/HTTPS | Flexible queries, frontend-heavy apps |
| gRPC | HTTP/2 | High-performance, microservice-to-service |
| WebSockets | TCP | Real-time bidirectional communication |
| Serverless | HTTP (FaaS) | Event-triggered, auto-scaling functions |

---

## 🌐 RESTful APIs

REST (Representational State Transfer) is the most widely used API style. It uses standard **HTTP methods** and **URLs** to represent resources.

### HTTP Methods
| Method | Action | Example |
|--------|--------|---------|
| GET | Retrieve data | `GET /api/users` |
| POST | Create new data | `POST /api/users` |
| PUT | Update (full replace) | `PUT /api/users/1` |
| PATCH | Update (partial) | `PATCH /api/users/1` |
| DELETE | Delete data | `DELETE /api/users/1` |

### REST API with Express.js
```js
const express = require('express');
const router = express.Router();

// GET all users
router.get('/users', async (req, res) => {
  const users = await User.findAll();
  res.json(users);
});

// POST create user
router.post('/users', async (req, res) => {
  const { name, email } = req.body;
  const user = await User.create({ name, email });
  res.status(201).json(user);
});

// DELETE user
router.delete('/users/:id', async (req, res) => {
  await User.destroy({ where: { id: req.params.id } });
  res.status(204).send();
});

module.exports = router;
```

### REST API with FastAPI (Python)
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class UserCreate(BaseModel):
    name: str
    email: str

@app.get("/users")
async def get_users():
    return [{"id": 1, "name": "Tito"}]

@app.post("/users", status_code=201)
async def create_user(user: UserCreate):
    return {"id": 2, **user.dict()}

@app.delete("/users/{user_id}", status_code=204)
async def delete_user(user_id: int):
    return None
```

### REST Best Practices
- ✅ Use nouns for URLs, not verbs (`/users` not `/getUsers`)
- ✅ Return appropriate HTTP status codes (200, 201, 400, 404, 500)
- ✅ Version your API (`/api/v1/users`)
- ✅ Use pagination for large datasets
- ✅ Document with Swagger/OpenAPI

---

## 🔷 GraphQL

GraphQL is a query language for APIs. Instead of fixed endpoints, clients **request exactly the data they need** — no more, no less.

### REST vs GraphQL Comparison
```
REST:   GET /users/1 → Returns ALL user fields (over-fetching)
        GET /users/1/posts → Separate request needed (under-fetching)

GraphQL: One query → Returns only what you ask for
```

### GraphQL Query Example
```graphql
# Client sends this query
query {
  user(id: 1) {
    name
    email
    posts {
      title
      createdAt
    }
  }
}

# Server returns exactly this
{
  "data": {
    "user": {
      "name": "Tito",
      "email": "tito@example.com",
      "posts": [
        { "title": "My First Post", "createdAt": "2025-01-01" }
      ]
    }
  }
}
```

### GraphQL Server with Apollo (Node.js)
```js
const { ApolloServer, gql } = require('apollo-server');

const typeDefs = gql`
  type User {
    id: ID!
    name: String!
    email: String!
  }
  type Query {
    user(id: ID!): User
    users: [User]
  }
`;

const resolvers = {
  Query: {
    user: (_, { id }) => users.find(u => u.id === id),
    users: () => users
  }
};

const server = new ApolloServer({ typeDefs, resolvers });
server.listen(4000);
```

### When to use GraphQL
✅ Mobile apps where bandwidth matters
✅ Complex data with many relationships
✅ Frontend teams need flexibility
❌ Simple CRUD APIs (REST is easier)

---

## ⚡ gRPC — High-Performance RPC

gRPC uses **Protocol Buffers (protobuf)** — a binary serialization format — over **HTTP/2**, making it 5–10x faster than REST for service-to-service communication.

### Define a Service (`.proto` file)
```proto
syntax = "proto3";

service UserService {
  rpc GetUser (UserRequest) returns (UserResponse);
}

message UserRequest {
  int32 id = 1;
}

message UserResponse {
  int32 id = 1;
  string name = 2;
  string email = 3;
}
```

### gRPC Server (Node.js)
```js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDef = protoLoader.loadSync('user.proto');
const proto = grpc.loadPackageDefinition(packageDef);

function getUser(call, callback) {
  callback(null, { id: call.request.id, name: 'Tito', email: 'tito@example.com' });
}

const server = new grpc.Server();
server.addService(proto.UserService.service, { getUser });
server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), () => server.start());
```

### When to use gRPC
✅ Microservice-to-microservice communication
✅ Performance-critical internal APIs
✅ Streaming large data between services
❌ Public APIs consumed by browsers (use REST/GraphQL)

---

## 🔄 WebSockets — Real-Time Communication

WebSockets create a **persistent, bidirectional connection** between client and server. Unlike HTTP (request → response), WebSockets allow the server to **push** data to the client at any time.

```
HTTP:       Client → Request → Server → Response → Connection Closed
WebSocket:  Client ←→ Persistent Connection ←→ Server (always open)
```

### WebSocket Server with Node.js (ws library)
```js
const WebSocket = require('ws');
const wss = new WebSocket.Server({ port: 8080 });

wss.on('connection', (ws) => {
  console.log('Client connected');

  ws.on('message', (message) => {
    console.log('Received:', message);
    // Broadcast to all clients
    wss.clients.forEach(client => {
      if (client.readyState === WebSocket.OPEN) {
        client.send(`Echo: ${message}`);
      }
    });
  });

  ws.on('close', () => console.log('Client disconnected'));
});
```

### When to use WebSockets
✅ Chat applications
✅ Live sports scores / stock tickers
✅ Collaborative editing (Google Docs-style)
✅ Gaming
❌ Standard data fetching (use REST)

---

## ☁️ Serverless (AWS Lambda, Firebase Functions)

Serverless means you write functions that are triggered by events — the cloud provider handles all infrastructure, scaling, and servers.

### AWS Lambda Example (Node.js)
```js
exports.handler = async (event) => {
  const { name } = JSON.parse(event.body);
  return {
    statusCode: 200,
    body: JSON.stringify({ message: `Hello, ${name}!` })
  };
};
```

### Firebase Cloud Function
```js
const functions = require('firebase-functions');

exports.helloWorld = functions.https.onRequest((req, res) => {
  res.json({ message: 'Hello from Firebase!' });
});
```

### When to use Serverless
✅ Event-triggered tasks (image processing, email sending)
✅ APIs with unpredictable traffic
✅ Reducing infrastructure management
❌ Long-running processes (has execution time limits)

---

## 📚 Resources

- [REST API Design Best Practices](https://restfulapi.net/)
- [GraphQL Official Documentation](https://graphql.org/learn/)
- [gRPC Documentation](https://grpc.io/docs/)
- [Socket.io (WebSockets made easy)](https://socket.io/docs/v4/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
