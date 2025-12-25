# Session Stores

By default, `express-session` stores session data in the server's memory (`MemoryStore`). This is fine for development but has serious drawbacks for production.

## 1. Why use a Session Store?

| Feature | `MemoryStore` (Default) | Persistent Store (MongoDB, Redis, etc.) |
| :--- | :--- | :--- |
| **Persistence** | Data lost on server restart. | Data survives server restarts. |
| **Scalability** | Not shared between multiple server instances. | Multiple servers can access the same store. |
| **Performance** | Fast (RAM) but can lead to memory leaks. | Fast (Redis) or reliable (MongoDB/SQL). |

---

## 2. Using MongoDB for Sessions (`connect-mongo`)

This is the most common choice if you are already using MongoDB for your app data.

### Installation
```bash
npm install connect-mongo
```

### Configuration
```javascript
const session = require('express-session');
const MongoStore = require('connect-mongo');

app.use(session({
  secret: 'keyboard cat',
  resave: false,
  saveUninitialized: false,
  store: MongoStore.create({
    mongoUrl: 'mongodb://localhost:27017/test-app',
    ttl: 14 * 24 * 60 * 60, // Time to live (14 days)
    autoRemove: 'native' // Default
  })
}));
```

---

## 3. Using Redis for Sessions (`connect-redis`)

Redis is an in-memory database, making it extremely fast for session management.

### Installation
```bash
npm install redis connect-redis
```

### Configuration
```javascript
const { RedisStore } = require('connect-redis');
const { createClient } = require('redis');

// Initialize client
let redisClient = createClient();
redisClient.connect().catch(console.error);

// Initialize store
let redisStore = new RedisStore({
  client: redisClient,
  prefix: "myapp:",
});

app.use(session({
  store: redisStore,
  resave: false,
  saveUninitialized: false,
  secret: "keyboard cat",
}));
```

---

## 4. Other Available Stores

Express-session supports many other databases:
- **PostgreSQL**: `connect-pg-simple`
- **MySQL**: `express-mysql-session`
- **SQLite**: `connect-sqlite3`

---

## 5. Security Best Practices for Session Stores

1.  **TTL (Time To Live)**: Always set an expiration time for sessions so old data is cleaned up automatically.
2.  **Encryption**: If you store sensitive data in the session, ensure the database/store is encrypted at rest.
3.  **Authentication**: Ensure your session store (like Redis or MongoDB) requires a password and isn't exposed to the public internet.
