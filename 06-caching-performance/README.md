# ⚡ 06 — Caching & Performance Optimization

A fast API isn't just about clean code — it's about architecture decisions that reduce latency, handle load, and keep response times low even under heavy traffic. This section covers the full performance toolkit.

---

## 📌 Performance Pillars

| Pillar | Goal |
|--------|------|
| Caching | Serve data without hitting the database |
| Load Balancing | Distribute traffic across multiple servers |
| Profiling & Monitoring | Identify bottlenecks and track system health |
| Performance Tuning | Optimize queries, algorithms, and I/O |
| Async Processing | Offload heavy tasks from the request cycle |

---

## 🗃️ Caching Strategies

Caching stores frequently accessed data in a fast layer (usually in memory) so your app doesn't repeatedly run expensive operations.

### Cache Hit vs Cache Miss
```
Cache Hit:   Request → Cache → Response   (fast, ~1ms)
Cache Miss:  Request → Cache (empty) → Database → Cache → Response (slow, ~100ms)
```

### Redis Caching (Node.js)
```js
const redis = require('ioredis');
const client = new redis();

async function getProduct(productId) {
  const cacheKey = `product:${productId}`;
  
  // Check cache first
  const cached = await client.get(cacheKey);
  if (cached) {
    console.log('Cache HIT');
    return JSON.parse(cached);
  }

  // Cache miss — fetch from DB
  console.log('Cache MISS');
  const product = await db.query('SELECT * FROM products WHERE id = $1', [productId]);
  
  // Store in cache for 1 hour (3600 seconds)
  await client.setex(cacheKey, 3600, JSON.stringify(product.rows[0]));
  
  return product.rows[0];
}
```

### Cache Invalidation — When to Clear the Cache
```js
async function updateProduct(productId, data) {
  // Update DB
  await db.query('UPDATE products SET name=$1 WHERE id=$2', [data.name, productId]);
  
  // Invalidate cache — force next request to fetch fresh data
  await client.del(`product:${productId}`);
}
```

### Caching Strategies Explained

| Strategy | Description | When to Use |
|----------|-------------|-------------|
| **Cache-Aside** | App checks cache, falls back to DB | General-purpose (most common) |
| **Write-Through** | Write to cache AND DB simultaneously | When data must always be consistent |
| **Write-Behind** | Write to cache first, DB later async | High-write workloads |
| **Read-Through** | Cache layer handles DB reads automatically | Simplified app code |
| **TTL-based** | Cache expires after a set time | Data that changes periodically |

### Memcached vs Redis
| | Redis | Memcached |
|--|-------|-----------|
| Data Structures | Strings, Lists, Sets, Hashes, Sorted Sets | Strings only |
| Persistence | Yes (RDB + AOF) | No |
| Pub/Sub | Yes | No |
| Clustering | Yes | Yes |
| Use Case | Sessions, queues, caching, real-time | Pure high-performance caching |

> **Recommendation**: Use Redis — it does everything Memcached does, plus much more.

---

## ⚖️ Scaling & Load Balancing

When a single server can't handle your traffic, you scale.

### Vertical Scaling vs Horizontal Scaling
```
Vertical:    1 server with 8 CPU → 1 server with 32 CPU (upgrade hardware)
Horizontal:  1 server → 4 servers behind a load balancer (add more nodes)
```

> Horizontal scaling is preferred — it's more cost-effective and fault-tolerant.

### Nginx as a Load Balancer
```nginx
# nginx.conf
http {
  upstream backend_servers {
    # Round-robin by default
    server api1.example.com:3000;
    server api2.example.com:3000;
    server api3.example.com:3000;
  }

  server {
    listen 80;
    location / {
      proxy_pass http://backend_servers;
    }
  }
}
```

### Load Balancing Algorithms
| Algorithm | Description |
|-----------|-------------|
| **Round Robin** | Requests distributed evenly in order |
| **Least Connections** | New request goes to server with fewest active connections |
| **IP Hash** | Same client always goes to same server (sticky sessions) |
| **Weighted** | More powerful servers receive more traffic |

### Database Scaling Patterns
```
Read Replicas:    One primary (writes) + multiple replicas (reads)
Sharding:         Split data across multiple databases by key range
Connection Pooling: Reuse DB connections instead of creating new ones

# Connection Pooling with PgBouncer or within your app:
const { Pool } = require('pg');
const pool = new Pool({ max: 20 }); // Max 20 concurrent DB connections
```

---

## 📊 Profiling & Monitoring

You can't optimize what you can't measure. Monitoring gives you real-time visibility into system health and performance.

### Key Metrics to Track
| Metric | Description | Tool |
|--------|-------------|------|
| **Latency** | Response time per request | Prometheus, Grafana |
| **Throughput** | Requests per second | Prometheus |
| **Error Rate** | % of failed requests | Sentry, Datadog |
| **CPU Usage** | Server processing load | Node exporter + Grafana |
| **Memory Usage** | RAM consumption | Node exporter + Grafana |
| **DB Query Time** | Slow query detection | pg_stat_statements |

### Prometheus + Grafana Setup (Node.js)
```js
const promClient = require('prom-client');

// Enable default metrics (CPU, memory, event loop)
promClient.collectDefaultMetrics();

// Custom HTTP request duration histogram
const httpRequestDuration = new promClient.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code'],
  buckets: [0.01, 0.05, 0.1, 0.5, 1, 2, 5]
});

// Middleware to track all requests
app.use((req, res, next) => {
  const end = httpRequestDuration.startTimer();
  res.on('finish', () => {
    end({ method: req.method, route: req.path, status_code: res.statusCode });
  });
  next();
});

// Expose metrics endpoint for Prometheus to scrape
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', promClient.register.contentType);
  res.end(await promClient.register.metrics());
});
```

### Structured Logging with Winston
```js
const winston = require('winston');

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' })
  ]
});

// Use instead of console.log
logger.info('User created', { userId: 123, email: 'tito@example.com' });
logger.error('DB connection failed', { error: err.message });
```

---

## 🔧 Performance Tuning

### 1. N+1 Query Problem
The most common database performance killer.

```js
// ❌ BAD — N+1 queries (1 query for users + N queries for posts)
const users = await User.findAll();
for (const user of users) {
  user.posts = await Post.findAll({ where: { userId: user.id } }); // N extra queries!
}

// ✅ GOOD — Eager loading (2 queries total)
const users = await User.findAll({ include: Post });
```

### 2. Database Query Optimization
```sql
-- ❌ BAD — Full table scan
SELECT * FROM orders WHERE YEAR(created_at) = 2025;

-- ✅ GOOD — Uses index
SELECT * FROM orders WHERE created_at >= '2025-01-01' AND created_at < '2026-01-01';

-- ✅ Use EXPLAIN to analyze query plan
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 1;
```

### 3. HTTP Response Compression
```js
const compression = require('compression');
app.use(compression()); // Compress all responses with gzip
```

### 4. Connection Pooling
```python
# Django — database connection pooling
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'CONN_MAX_AGE': 60,  # Reuse connections for 60 seconds
    }
}
```

### 5. Pagination — Never return all records
```js
// ✅ Always paginate large datasets
app.get('/api/products', async (req, res) => {
  const { page = 1, limit = 20 } = req.query;
  const offset = (page - 1) * limit;
  
  const products = await Product.findAndCountAll({
    limit: parseInt(limit),
    offset: parseInt(offset)
  });

  res.json({
    data: products.rows,
    total: products.count,
    page: parseInt(page),
    totalPages: Math.ceil(products.count / limit)
  });
});
```

---

## 🔄 Queues & Async Processing

Move heavy tasks out of the HTTP request cycle to keep responses fast.

### BullMQ — Job Queue (Node.js + Redis)
```js
const { Queue, Worker } = require('bullmq');
const connection = { host: 'localhost', port: 6379 };

// Add job to queue (happens in request handler — fast)
const emailQueue = new Queue('emails', { connection });

app.post('/register', async (req, res) => {
  const user = await User.create(req.body);
  
  // Add email job to queue — don't await it!
  await emailQueue.add('welcome-email', { userId: user.id, email: user.email });
  
  res.status(201).json(user); // Respond immediately
});

// Worker processes job in background (separate process)
const worker = new Worker('emails', async (job) => {
  const { email } = job.data;
  await sendWelcomeEmail(email);
  console.log(`Welcome email sent to ${email}`);
}, { connection });
```

### Celery — Task Queue (Python)
```python
from celery import Celery

app = Celery('tasks', broker='redis://localhost:6379/0')

@app.task
def send_welcome_email(user_id, email):
    # This runs asynchronously in a worker process
    send_email(email, subject="Welcome!")

# Trigger in your Django/Flask view — non-blocking
send_welcome_email.delay(user.id, user.email)
```

---

## 🎯 Performance Checklist

```
Database Layer:
☐ Indexes on frequently queried columns
☐ Avoid N+1 queries (use eager loading / joins)
☐ Use connection pooling
☐ Cache expensive queries in Redis

API Layer:
☐ Enable gzip compression
☐ Paginate all list endpoints
☐ Use async/await properly (no blocking the event loop)
☐ Offload heavy tasks to job queues

Infrastructure:
☐ Load balancer in front of multiple app instances
☐ CDN for static assets
☐ Read replicas for heavy read workloads
☐ Auto-scaling based on CPU/memory thresholds

Monitoring:
☐ Prometheus + Grafana for metrics
☐ Structured logging (JSON format)
☐ Error tracking (Sentry)
☐ Uptime monitoring (Pingdom, UptimeRobot)
```

---

## 📚 Resources

- [Redis Documentation](https://redis.io/docs/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Getting Started](https://grafana.com/docs/grafana/latest/getting-started/)
- [BullMQ Documentation](https://docs.bullmq.io/)
- [High Performance Browser Networking (Free Book)](https://hpbn.co/)
- [Use The Index, Luke — Database Performance](https://use-the-index-luke.com/)
