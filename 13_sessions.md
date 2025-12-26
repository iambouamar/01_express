# Express.js Sessions (`express-session`)

Sessions allow you to store data about a user across multiple requests. Unlike cookies (stored on the client), session data is stored on the **server**, and only a session ID is stored in a cookie on the client.

## 1. Installation

```bash
npm install express-session
```

## 2. Basic Setup

```javascript
const express = require('express');
const session = require('express-session');
const app = express();

app.use(session({
  secret: 'your-secret-key', // Secret used to sign the session ID cookie
  resave: false,             // Don't save session if unmodified
  saveUninitialized: false,  // Don't create session until something is stored
  cookie: { 
    maxAge: 60000,           // 1 minute in ms
    secure: false            // Set to true if using HTTPS
  }
}));

app.listen(3000);
```

---

## 3. Storing and Accessing Data

You can use the `req.session` object to store or retrieve data.

```javascript
app.get('/login', (req, res) => {
  // Store data in session
  req.session.user = { id: 1, name: 'John Doe' };
  res.send('Logged in and session created!');
});

app.get('/profile', (req, res) => {
  // Access data from session
  if (req.session.user) {
    res.send(`Welcome back, ${req.session.user.name}`);
  } else {
    res.send('Please log in first');
  }
});
```

---

## 4. Session Lifetime and Methods

### `req.session.destroy()`
Clears the session from the server and removes the data.

```javascript
app.get('/logout', (req, res) => {
  req.session.destroy((err) => {
    if (err) {
      return res.send('Error logging out');
    }
    res.send('Logged out successfully');
  });
});
```

### `req.sessionID`
To get the current session ID.

---

## 5. Important Configuration Options

| Option | Description |
| :--- | :--- |
| `secret` | Required. String used to sign the session ID cookie. |
| `resave` | Forces the session to be saved back to the session store, even if the session was never modified. |
| `saveUninitialized` | Forces a session that is "uninitialized" to be saved to the store. |
| `cookie` | Settings object for the session ID cookie (e.g., `maxAge`, `httpOnly`, `secure`). |
| `store` | The session store instance (defaults to `MemoryStore` in RAM). |

> **Note**: `MemoryStore` is not designed for production as it will leak memory and won't work across multiple servers. Use stores like `connect-mongo` or `connect-redis` for production.

---

## 6. Behavior Note

If `saveUninitialized` is set to `false` (as recommended), the session cookie will **not** be sent to the client (browser) unless the `req.session` object is actually modified (e.g., by adding data to it). This helps in saving storage and complying with cookie consent regulations.
