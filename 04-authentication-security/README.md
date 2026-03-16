# 🔐 04 — Authentication & Security

Authentication verifies **who you are**. Authorization verifies **what you're allowed to do**. Together, they protect your backend from unauthorized access and malicious attacks.

---

## 📌 Auth Methods Overview

| Method | Description | Use Case |
|--------|-------------|----------|
| JWT | Stateless token-based auth | APIs, SPAs, mobile apps |
| OAuth 2.0 | Delegated access (login with Google/GitHub) | Third-party integrations |
| OpenID Connect | Identity layer on top of OAuth 2.0 | SSO, federated identity |
| Session-based | Server stores session state | Traditional web apps |
| API Keys | Simple token for server-to-server | Public APIs, webhooks |

---

## 🎫 JWT — JSON Web Tokens

A JWT is a **compact, self-contained token** that encodes user identity and claims. The server doesn't need to look up a session in the database — it just verifies the token's signature.

### JWT Structure
```
header.payload.signature

eyJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOjF9.abc123xyz
     ↑ Header            ↑ Payload        ↑ Signature
```

Each part is Base64-encoded JSON:
```json
// Header
{ "alg": "HS256", "typ": "JWT" }

// Payload (claims)
{ "userId": 1, "email": "tito@example.com", "exp": 1700000000 }

// Signature = HMACSHA256(base64(header) + "." + base64(payload), SECRET_KEY)
```

### JWT Authentication Flow
```
1. User logs in with email + password
2. Server verifies credentials
3. Server generates JWT and sends it to client
4. Client stores JWT (localStorage or httpOnly cookie)
5. Client sends JWT in Authorization header on every request
6. Server verifies JWT signature — no DB lookup needed
```

### Implementing JWT in Node.js
```js
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');

const SECRET = process.env.JWT_SECRET;

// LOGIN — Generate token
app.post('/auth/login', async (req, res) => {
  const { email, password } = req.body;
  const user = await User.findOne({ where: { email } });

  if (!user || !await bcrypt.compare(password, user.password)) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  const token = jwt.sign(
    { userId: user.id, email: user.email },
    SECRET,
    { expiresIn: '1h' }
  );

  res.json({ token });
});

// MIDDLEWARE — Protect routes
function authenticate(req, res, next) {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'No token provided' });
  }

  try {
    const token = authHeader.split(' ')[1];
    req.user = jwt.verify(token, SECRET);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid or expired token' });
  }
}

// PROTECTED ROUTE
app.get('/api/profile', authenticate, (req, res) => {
  res.json({ user: req.user });
});
```

### JWT Best Practices
- ✅ Use short expiry (15min–1h) with refresh tokens for long sessions
- ✅ Store in **httpOnly cookies** (not localStorage — XSS safe)
- ✅ Use strong secrets (256-bit+)
- ✅ Always verify signature before trusting claims
- ❌ Never store sensitive data in JWT payload (it's only Base64-encoded, not encrypted)

---

## 🔑 OAuth 2.0 — Delegated Authorization

OAuth 2.0 allows users to grant a third-party app limited access to their account on another service — **without sharing their password**.

### Common OAuth Flow (Authorization Code)
```
1. User clicks "Login with Google"
2. Your app redirects to Google's auth page
3. User approves → Google redirects back to your app with an AUTH CODE
4. Your backend exchanges AUTH CODE for ACCESS TOKEN (server-to-server)
5. Use ACCESS TOKEN to call Google APIs on behalf of the user
```

### OAuth 2.0 Roles
| Role | Description |
|------|-------------|
| **Resource Owner** | The user |
| **Client** | Your application |
| **Authorization Server** | Google, GitHub, etc. |
| **Resource Server** | The API being accessed (e.g., Google Drive) |

### OAuth with Passport.js (Node.js)
```js
const passport = require('passport');
const GoogleStrategy = require('passport-google-oauth20').Strategy;

passport.use(new GoogleStrategy({
  clientID: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  callbackURL: '/auth/google/callback'
}, async (accessToken, refreshToken, profile, done) => {
  // Find or create user in your DB
  const user = await User.findOrCreate({ googleId: profile.id });
  return done(null, user);
}));

app.get('/auth/google', passport.authenticate('google', { scope: ['profile', 'email'] }));

app.get('/auth/google/callback',
  passport.authenticate('google', { failureRedirect: '/login' }),
  (req, res) => res.redirect('/dashboard')
);
```

---

## 🪪 OpenID Connect (OIDC)

OpenID Connect is an **identity layer built on top of OAuth 2.0**. While OAuth 2.0 answers "can this app access this resource?", OIDC answers "who is this user?"

OIDC adds an **ID Token** (a JWT containing user identity) alongside the OAuth access token.

```
OAuth 2.0  = Authorization ("Can you do X?")
OIDC       = Authentication ("Who are you?")
```

### Use cases
- Single Sign-On (SSO) — login once, access multiple apps
- Federated identity (Azure AD, Okta, Auth0)

---

## 🛡️ API Security Best Practices

### 1. Input Validation
Never trust user input. Always validate and sanitize.

```js
const { body, validationResult } = require('express-validator');

app.post('/users',
  body('email').isEmail().normalizeEmail(),
  body('name').trim().isLength({ min: 2, max: 100 }),
  (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) return res.status(400).json({ errors: errors.array() });
    // Proceed...
  }
);
```

### 2. CORS — Cross-Origin Resource Sharing
Controls which origins can access your API.

```js
const cors = require('cors');

app.use(cors({
  origin: ['https://yourfrontend.com'],  // Whitelist specific origins
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  credentials: true
}));
```

### 3. CSRF Protection
CSRF (Cross-Site Request Forgery) tricks authenticated users into making unwanted requests.

```js
const csrf = require('csurf');
app.use(csrf({ cookie: true }));

app.get('/form', (req, res) => {
  res.render('form', { csrfToken: req.csrfToken() });
});
```

### 4. Rate Limiting
Prevent brute force and DoS attacks.

```js
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100,                  // Max 100 requests per window
  message: 'Too many requests, please try again later.'
});

app.use('/api', limiter);
```

### 5. Helmet — Security Headers
```js
const helmet = require('helmet');
app.use(helmet()); // Adds 11 security-related HTTP headers
```

### 6. Environment Variables
Never hardcode secrets. Use `.env` files.

```bash
# .env
DATABASE_URL=postgresql://user:password@localhost/mydb
JWT_SECRET=super_secret_key_256bit
GOOGLE_CLIENT_ID=your_google_client_id
```

```js
require('dotenv').config();
const secret = process.env.JWT_SECRET;
```

---

## 🚨 Common Security Vulnerabilities

| Vulnerability | Description | Prevention |
|---------------|-------------|------------|
| SQL Injection | Malicious SQL in input | Use parameterized queries / ORM |
| XSS | Injecting scripts into pages | Sanitize output, CSP headers |
| CSRF | Forged requests from other sites | CSRF tokens, SameSite cookies |
| Broken Auth | Weak login, exposed tokens | JWT best practices, MFA |
| Sensitive Data Exposure | Leaking PII, passwords | Encrypt data, use HTTPS |
| Rate Limiting | Brute force / DDoS | Rate limiting middleware |

---

## 📚 Resources

- [JWT.io — Decode & Verify JWTs](https://jwt.io/)
- [OAuth 2.0 Simplified](https://www.oauth.com/)
- [OWASP Top 10 Security Risks](https://owasp.org/www-project-top-ten/)
- [Helmet.js Documentation](https://helmetjs.github.io/)
- [Auth0 — Identity Platform](https://auth0.com/docs/)
