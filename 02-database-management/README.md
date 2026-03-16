# 🗄️ 02 — Database Management

Databases are where your application stores, retrieves, and manages data. Choosing the right type of database for your use case is one of the most important backend decisions you'll make.

---

## 📌 Types of Databases

| Type | Description | Examples |
|------|-------------|---------|
| SQL (Relational) | Structured tables with relationships | PostgreSQL, MySQL, MariaDB |
| NoSQL | Flexible, schema-less storage | MongoDB, Redis, Cassandra |
| In-Memory | Ultra-fast key-value store | Redis, Memcached |
| Time-Series | Optimized for time-stamped data | InfluxDB, TimescaleDB |

---

## 🟦 SQL Databases — Relational

SQL databases store data in **tables** with rows and columns. They enforce a strict schema and support complex queries using **SQL (Structured Query Language)**.

### PostgreSQL — The Most Advanced Open Source SQL DB
```sql
-- Create a table
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Insert a record
INSERT INTO users (name, email) VALUES ('Tito', 'tito@example.com');

-- Query with a join
SELECT u.name, o.product
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE u.id = 1;
```

### When to use SQL
✅ Financial systems, e-commerce (strict data integrity)
✅ Complex relationships between entities
✅ Reporting & analytics requiring complex queries
❌ Storing unstructured/flexible data (use NoSQL)

---

## 🟩 NoSQL Databases — Flexible & Scalable

NoSQL databases don't use fixed schemas. They are optimized for specific access patterns and horizontal scaling.

### MongoDB — Document Store
Stores data as **JSON-like documents**. Great for flexible schemas.

```js
// Insert a document
db.users.insertOne({
  name: "Tito",
  email: "tito@example.com",
  skills: ["Python", "Django", "Node.js"],
  createdAt: new Date()
});

// Query documents
db.users.find({ name: "Tito" });
```

### Redis — In-Memory Key-Value Store
Redis is used primarily for **caching**, **sessions**, and **real-time pub/sub**.

```bash
# Set a value with expiry (TTL)
SET session:user123 "active" EX 3600

# Get a value
GET session:user123

# Increment a counter
INCR page_views
```

### Cassandra — Wide-Column Store
Built for massive scale across distributed nodes — used by Netflix, Instagram.

### When to use NoSQL
✅ Real-time apps (chat, gaming leaderboards)
✅ Content management with varying fields
✅ High-velocity data ingestion
❌ Complex multi-table joins (use SQL)

---

## 🔗 ORMs — Object-Relational Mappers

ORMs let you interact with your database using your programming language instead of raw SQL. They map database tables to classes/objects.

### Why use an ORM?
- Write database logic in your app language (Python, JS, etc.)
- Protection from SQL injection by default
- Easier migrations and schema management

### Sequelize (Node.js)
```js
const { DataTypes } = require('sequelize');

const User = sequelize.define('User', {
  name: { type: DataTypes.STRING, allowNull: false },
  email: { type: DataTypes.STRING, unique: true }
});

// Query
const users = await User.findAll({ where: { name: 'Tito' } });
```

### TypeORM (TypeScript / Node.js)
```typescript
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column({ unique: true })
  email: string;
}
```

### Prisma (Modern TypeScript ORM)
```typescript
// schema.prisma
model User {
  id    Int    @id @default(autoincrement())
  name  String
  email String @unique
}

// Query
const user = await prisma.user.findUnique({ where: { email: 'tito@example.com' } });
```

### Django ORM (Python)
```python
# Define model
class User(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)

# Query
user = User.objects.get(email='tito@example.com')
```

---

## ⚡ Database Optimization

Slow databases kill application performance. Here are the key optimization techniques:

### 1. Indexing
An index is like a book's table of contents — it speeds up lookups dramatically.

```sql
-- Create an index on the email column
CREATE INDEX idx_users_email ON users(email);

-- Composite index (multiple columns)
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);
```

> ⚠️ Indexes speed up reads but **slow down writes**. Only index columns you query frequently.

### 2. Caching
Cache frequently read data in Redis to avoid hitting the database repeatedly.

```python
import redis
import json

r = redis.Redis(host='localhost', port=6379)

def get_user(user_id):
    cached = r.get(f"user:{user_id}")
    if cached:
        return json.loads(cached)  # Return from cache
    
    user = User.objects.get(id=user_id)  # Hit DB only if not cached
    r.setex(f"user:{user_id}", 3600, json.dumps(user.to_dict()))
    return user
```

### 3. Replication
Replication keeps copies of your database on multiple servers:
- **Primary** node handles writes
- **Replica** nodes handle reads (read scaling)

---

## 🔒 Transactions & Concurrency

A **transaction** groups multiple operations so they either all succeed or all fail — ensuring data consistency.

```sql
BEGIN;
  UPDATE accounts SET balance = balance - 500 WHERE id = 1;
  UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT;
-- If any step fails, ROLLBACK undoes everything
```

### ACID Properties
| Property | Meaning |
|----------|---------|
| **A**tomicity | All or nothing |
| **C**onsistency | Data remains valid |
| **I**solation | Transactions don't interfere |
| **D**urability | Committed data persists |

---

## 🔐 Database Security & Backup

### Security Best Practices
- ✅ Use environment variables for DB credentials (never hardcode)
- ✅ Use parameterized queries (prevent SQL injection)
- ✅ Restrict DB user permissions (principle of least privilege)
- ✅ Enable SSL for database connections
- ✅ Use firewalls to restrict DB port access

### Backup Strategies
- **Full backup** — Complete copy of entire database
- **Incremental backup** — Only changes since last backup
- **Point-in-time recovery** — Restore DB to any specific moment

```bash
# PostgreSQL backup
pg_dump mydb > backup_$(date +%Y%m%d).sql

# Restore
psql mydb < backup_20250101.sql
```

---

## 📚 Resources

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [MongoDB University (Free)](https://learn.mongodb.com/)
- [Redis Documentation](https://redis.io/docs/)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Use The Index, Luke — SQL Indexing Guide](https://use-the-index-luke.com/)
