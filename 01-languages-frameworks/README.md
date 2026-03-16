# 🧑‍💻 01 — Backend Languages & Frameworks

Backend languages are the foundation of server-side development. Your choice of language influences performance, ecosystem, hiring market, and the types of problems you can solve efficiently.

---

## 📌 Languages at a Glance

| Language | Best For | Popular Frameworks |
|----------|----------|--------------------|
| JavaScript (Node.js) | Real-time apps, APIs, microservices | Express.js, Fastify, NestJS |
| Python | AI/ML backends, data APIs, rapid prototyping | Django, Flask, FastAPI |
| Java / Scala | Enterprise systems, high-throughput services | Spring, Spring Boot |
| PHP | Web backends, CMS, legacy systems | Laravel, Symfony |
| Rust | High-performance, systems-level backends | Rocket, Actix-Web |
| Go (Golang) | Cloud-native apps, microservices, CLI tools | Fiber, Gin, Chi |
| C# | Microsoft ecosystem, enterprise APIs | ASP.NET Core |

---

## 🟨 JavaScript — Node.js + Express.js

Node.js runs JavaScript on the server using a **non-blocking, event-driven** model — making it excellent for I/O-heavy applications like chat apps, APIs, and streaming services.

### Why Node.js?
- Same language on frontend and backend (full-stack JavaScript)
- Massive npm ecosystem
- Great for real-time applications (WebSockets, chat, notifications)

### Express.js — Minimal & Flexible
```js
const express = require('express');
const app = express();

app.get('/api/hello', (req, res) => {
  res.json({ message: 'Hello, World!' });
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

### When to use Node.js
✅ Real-time apps (chat, live dashboards)
✅ REST APIs with high concurrency
✅ Microservices
❌ CPU-intensive tasks (video encoding, heavy computation)

---

## 🐍 Python — Django, Flask, FastAPI

Python is loved for its readable syntax and is the dominant language in AI/ML backends.

### Django — Batteries Included
Django is a full-featured framework with ORM, admin panel, authentication, and templating out of the box.

```python
# views.py
from django.http import JsonResponse

def hello(request):
    return JsonResponse({"message": "Hello from Django!"})
```

### Flask — Micro Framework
Lightweight and flexible — you add only what you need.

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/api/hello')
def hello():
    return jsonify(message="Hello from Flask!")
```

### FastAPI — Modern & Fast
Built for speed and async support. Auto-generates API docs (Swagger UI).

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/api/hello")
async def hello():
    return {"message": "Hello from FastAPI!"}
```

### When to use Python
✅ AI/ML powered APIs
✅ Data processing pipelines
✅ Rapid prototyping
❌ High-concurrency systems (use Node.js or Go instead)

---

## ☕ Java / Scala — Spring Boot

Java is the backbone of enterprise backend development. Spring Boot makes configuration minimal and deployment fast.

```java
@RestController
public class HelloController {
    @GetMapping("/api/hello")
    public String hello() {
        return "Hello from Spring Boot!";
    }
}
```

### When to use Java/Spring Boot
✅ Large enterprise applications
✅ Systems requiring strict typing and reliability
✅ Banking, insurance, telecom backends

---

## 🐘 PHP — Laravel

Despite its age, PHP powers ~77% of all websites. Laravel brings modern MVC patterns to PHP.

```php
Route::get('/api/hello', function () {
    return response()->json(['message' => 'Hello from Laravel!']);
});
```

### When to use PHP
✅ CMS platforms (WordPress, Drupal)
✅ Quick web apps
✅ Projects with existing PHP infrastructure

---

## 🦀 Rust — Rocket / Actix-Web

Rust provides memory safety without a garbage collector — making it blazing fast and safe.

```rust
#[get("/hello")]
fn hello() -> &'static str {
    "Hello from Rocket!"
}
```

### When to use Rust
✅ Performance-critical backends
✅ Systems programming + backend hybrid
✅ When you need C-level speed with safety

---

## 🐹 Go (Golang) — Gin / Fiber

Go was designed at Google for building scalable cloud-native services. It's simple, compiled, and extremely fast.

```go
package main

import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()
    r.GET("/api/hello", func(c *gin.Context) {
        c.JSON(200, gin.H{"message": "Hello from Gin!"})
    })
    r.Run(":3000")
}
```

### When to use Go
✅ Microservices
✅ Cloud-native / Kubernetes-native services
✅ CLI tools with HTTP backends

---

## 🔷 C# — ASP.NET Core

Microsoft's ASP.NET Core is cross-platform, fast, and deeply integrated with Azure and the .NET ecosystem.

```csharp
app.MapGet("/api/hello", () => new { message = "Hello from ASP.NET Core!" });
```

### When to use C#
✅ Microsoft/Azure ecosystems
✅ Enterprise Windows environments
✅ Game backends (Unity uses C#)

---

## 🏆 How to Choose Your First Backend Language

```
Building AI APIs?           → Python (FastAPI)
Building microservices?     → Go or Node.js
Working in enterprise?      → Java (Spring Boot)
Need max performance?       → Rust or Go
Already know JavaScript?    → Node.js (Express / NestJS)
Microsoft stack?            → C# (ASP.NET Core)
```

---

## 📚 Resources

- [Node.js Official Docs](https://nodejs.org/en/docs)
- [Django Documentation](https://docs.djangoproject.com/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Spring Boot Guides](https://spring.io/guides)
- [The Rust Book](https://doc.rust-lang.org/book/)
- [Go Tour](https://go.dev/tour/)
