# Express.js Sessions Pt. 2 (Persistent Storage & Auth)

Building on the basics, Part 2 focuses on making sessions persistent and using them for authentication logic.

## 1. Why Persistent Storage?
By default, `express-session` uses `MemoryStore`.
- **Server Restart**: All users are logged out because memory is cleared.
- **Scalability**: Multiple server instances cannot share sessions.
- **Memory Leak**: Not suitable for production with many users.

## 2. Using a Session Store (e.g., MongoDB)

To persist sessions in a database, we use a "store" like `connect-mongo`.

### Installation
```bash
npm install connect-mongo mongoose
```

### Configuration
```javascript
const session = require('express-session');
const MongoStore = require('connect-mongo');

app.use(session({
  secret: 'my-secret',
  resave: false,
  saveUninitialized: false,
  store: MongoStore.create({
    mongoUrl: 'mongodb://localhost:27017/my-database',
    collectionName: 'sessions'
  }),
  cookie: { maxAge: 1000 * 60 * 60 * 24 } // 1 day
}));
```

---

## 3. Practical Authentication Flow

### Login Route
```javascript
app.post('/api/auth', (req, res) => {
  const { username, password } = req.body;
  
  // 1. Find user in DB and verify password
  // 2. If valid, attach user to session
  req.session.authenticated = true;
  req.session.user = { username, id: '123' };
  
  res.status(200).send('Logged in');
});
```

### Protection Middleware
```javascript
const authGuard = (req, res, next) => {
  if (req.session.authenticated) {
    next();
  } else {
    res.status(401).send('Unauthorized');
  }
};

app.get('/api/protected-data', authGuard, (req, res) => {
  res.send(`Secret data for ${req.session.user.username}`);
});
```

---

## 4. Session Identification

- **`req.sessionID`**: The unique ID for the current session.
- **`req.session.id`**: Same as above.
- **Signed Cookies**: Express signs the session ID cookie using the `secret`. This prevents users from tampering with the session ID.

---

## 5. Best Practices
1. **Never store passwords** in the session.
2. **Use `httpOnly: true`** in cookies to prevent XSS.
3. **Use `secure: true`** in production (HTTPS).
4. **Change secrets** regularly or use environment variables.
