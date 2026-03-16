# 🏗️ 05 — Advanced Backend Concepts

Once you've mastered the basics, these advanced concepts separate senior backend engineers from juniors. They cover how to **build systems that scale**, remain resilient, and communicate efficiently across many services.

---

## 📌 Advanced Topics Overview

| Topic | Core Idea |
|-------|-----------|
| Microservices | Split large apps into small independent services |
| Containers (Docker/Kubernetes) | Package and orchestrate services consistently |
| Message Brokers | Async communication between services |
| Serverless Architecture | Event-triggered functions, no server management |
| Event-Driven Architecture | Services react to events, not direct calls |
| Distributed Systems | Multiple nodes working as one system |
| Design Patterns | Proven solutions to recurring problems |

---

## 🧩 Microservices Architecture

A **monolith** puts all features in one codebase. A **microservice** splits each feature into its own independently deployable service.

```
Monolith:
┌─────────────────────────────┐
│  Users | Orders | Payments  │  ← One big app, one deployment
│  Products | Notifications   │
└─────────────────────────────┘

Microservices:
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Users   │  │  Orders  │  │ Payments │  ← Independent services
│ Service  │  │ Service  │  │ Service  │
└──────────┘  └──────────┘  └──────────┘
```

### Benefits
✅ Independent deployments (deploy Orders without touching Users)
✅ Independent scaling (scale Payment service during checkout peaks)
✅ Technology flexibility (each service can use a different language)

### Challenges
❌ More complex infrastructure
❌ Network latency between services
❌ Distributed transactions are harder

### Service Communication Patterns
```
Synchronous:  Service A → HTTP/gRPC → Service B (waits for response)
Asynchronous: Service A → Message Queue → Service B (doesn't wait)
```

---

## 🐳 Docker & Kubernetes

### Docker — Containerization
Docker packages your application and all its dependencies into a **container** — ensuring it runs the same everywhere.

```dockerfile
# Dockerfile for a Node.js app
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000
CMD ["node", "server.js"]
```

```bash
# Build and run
docker build -t my-api .
docker run -p 3000:3000 my-api
```

### Docker Compose — Multi-Service Setup
```yaml
# docker-compose.yml
version: '3.8'
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/myapp
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: password
      POSTGRES_DB: myapp
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### Kubernetes — Container Orchestration
Kubernetes (K8s) automates deployment, scaling, and management of containers across a cluster of servers.

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
spec:
  replicas: 3          # Run 3 instances of the API
  selector:
    matchLabels:
      app: api
  template:
    spec:
      containers:
      - name: api
        image: my-api:latest
        ports:
        - containerPort: 3000
```

---

## 📨 Message Brokers — Async Communication

Message brokers decouple services — the **producer** publishes a message and doesn't wait for the **consumer** to process it.

```
Without broker:  Order Service → Payment Service (synchronous, fragile)
With broker:     Order Service → [Queue] → Payment Service (async, resilient)
```

### RabbitMQ — Traditional Message Queue
```js
const amqp = require('amqplib');

// Producer — send a message
async function sendOrder(order) {
  const conn = await amqp.connect('amqp://localhost');
  const channel = await conn.createChannel();
  await channel.assertQueue('orders');
  channel.sendToQueue('orders', Buffer.from(JSON.stringify(order)));
}

// Consumer — process messages
async function processOrders() {
  const conn = await amqp.connect('amqp://localhost');
  const channel = await conn.createChannel();
  await channel.assertQueue('orders');
  channel.consume('orders', (msg) => {
    const order = JSON.parse(msg.content.toString());
    console.log('Processing order:', order);
    channel.ack(msg);
  });
}
```

### Apache Kafka — High-Throughput Event Streaming
Kafka is designed for **millions of events per second** — used by LinkedIn, Netflix, Uber.

```js
const { Kafka } = require('kafkajs');
const kafka = new Kafka({ brokers: ['localhost:9092'] });

// Producer
const producer = kafka.producer();
await producer.connect();
await producer.send({
  topic: 'user-events',
  messages: [{ value: JSON.stringify({ event: 'user.created', userId: 1 }) }]
});

// Consumer
const consumer = kafka.consumer({ groupId: 'notification-service' });
await consumer.connect();
await consumer.subscribe({ topic: 'user-events' });
await consumer.run({
  eachMessage: async ({ message }) => {
    const event = JSON.parse(message.value.toString());
    console.log('Event received:', event);
  }
});
```

### RabbitMQ vs Kafka
| | RabbitMQ | Kafka |
|--|----------|-------|
| Model | Message Queue | Event Log |
| Throughput | Medium | Very High |
| Message Retention | Until consumed | Configurable (days/weeks) |
| Use case | Task queues, RPC | Event streaming, audit log |

---

## ⚡ Serverless Architecture

Serverless = you write functions, the cloud runs them on-demand. No servers to manage, pay only for execution time.

```
Traditional:  Your server runs 24/7, you pay 24/7
Serverless:   Function runs for 200ms when triggered, you pay for 200ms
```

### Common Serverless Triggers
- HTTP request (API Gateway)
- Database change
- File upload (S3 event)
- Scheduled cron job
- Message queue event

```js
// AWS Lambda — triggered by API Gateway
exports.handler = async (event) => {
  const { pathParameters: { id } } = event;
  const user = await db.query('SELECT * FROM users WHERE id = $1', [id]);
  
  return {
    statusCode: 200,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(user.rows[0])
  };
};
```

---

## 🌊 Event-Driven Architecture

In event-driven systems, services **publish events** and other services **react** to those events — creating loose coupling.

```
User Service:    User signs up → publishes "user.created" event
Email Service:   Listens for "user.created" → sends welcome email
Analytics:       Listens for "user.created" → updates signup metrics
CRM Service:     Listens for "user.created" → creates CRM record
```

### Benefits
✅ Services are loosely coupled (Email doesn't know about User Service)
✅ Easy to add new consumers without changing producers
✅ Resilient — if Email Service is down, events are queued and processed later

---

## 🌐 Distributed Systems

A distributed system is a network of computers working together as a single system.

### Key Challenges
| Challenge | Description |
|-----------|-------------|
| **Consistency** | All nodes see the same data at the same time |
| **Availability** | System remains operational even if some nodes fail |
| **Partition Tolerance** | System works even if network splits |

> **CAP Theorem**: A distributed system can only guarantee 2 of these 3 properties at once.

### Distributed System Patterns
- **Load Balancing** — Distribute requests across multiple servers
- **Circuit Breaker** — Stop calling a failing service to allow recovery
- **Saga Pattern** — Manage distributed transactions across microservices
- **CQRS** — Separate read and write models for scalability

---

## 🏛️ Design Patterns

### MVC — Model View Controller
```
Model      → Data layer (database, business logic)
View       → Presentation layer (HTML, JSON response)
Controller → Request handling, coordinates M and V
```

### Singleton Pattern
Ensures only one instance of a class exists (e.g., DB connection pool).

```js
class DatabaseConnection {
  static instance = null;

  static getInstance() {
    if (!DatabaseConnection.instance) {
      DatabaseConnection.instance = new DatabaseConnection();
    }
    return DatabaseConnection.instance;
  }
}

const db1 = DatabaseConnection.getInstance();
const db2 = DatabaseConnection.getInstance();
console.log(db1 === db2); // true — same instance
```

### Factory Pattern
Creates objects without specifying exact class.

```js
class NotificationFactory {
  static create(type) {
    switch (type) {
      case 'email': return new EmailNotification();
      case 'sms':   return new SMSNotification();
      case 'push':  return new PushNotification();
      default: throw new Error(`Unknown notification type: ${type}`);
    }
  }
}

const notifier = NotificationFactory.create('email');
notifier.send('Hello!');
```

### Repository Pattern
Abstracts data access logic from business logic.

```js
class UserRepository {
  async findById(id) { return User.findByPk(id); }
  async findByEmail(email) { return User.findOne({ where: { email } }); }
  async create(data) { return User.create(data); }
  async delete(id) { return User.destroy({ where: { id } }); }
}

// In your service — no direct DB calls
class UserService {
  constructor(userRepo) { this.userRepo = userRepo; }
  async getUser(id) { return this.userRepo.findById(id); }
}
```

---

## 🔒 Security Best Practices (Systems Level)

- ✅ **Principle of Least Privilege** — Services only have access to what they need
- ✅ **Zero Trust Architecture** — Never assume a request is safe; always verify
- ✅ **Secrets Management** — Use Vault or AWS Secrets Manager, never env files in production
- ✅ **mTLS** — Mutual TLS for service-to-service authentication
- ✅ **API Gateway** — Centralize auth, rate limiting, logging at the gateway level
- ✅ **Audit Logging** — Log all sensitive operations with user ID and timestamp

---

## 📚 Resources

- [Docker Getting Started](https://docs.docker.com/get-started/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kafka Documentation](https://kafka.apache.org/documentation/)
- [RabbitMQ Tutorials](https://www.rabbitmq.com/getstarted.html)
- [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- [AWS Serverless Patterns](https://serverlessland.com/patterns)
- [Designing Data-Intensive Applications (Book)](https://dataintensive.net/)
