# Express.js Routers (`express.Router`)

As your application grows, keeping all routes in `app.js` becomes unmanageable. Routers allow you to modularize your code into "mini-apps".

## 1. Why use Routers?
- **Organization**: Group related routes (e.g., all user routes in `users.js`).
- **Maintainability**: Smaller, focused files are easier to debug and update.
- **Middleware**: Apply specific middleware only to a subset of routes.

## 2. Basic Router Implementation

### Step A: Create a Route File (`routes/users.js`)
```javascript
const express = require('express');
const router = express.Router();

// Get all users
router.get('/', (req, res) => {
  res.send({ data: [] });
});

// Get single user
router.get('/:id', (req, res) => {
  res.send({ id: req.params.id });
});

module.exports = router;
```

### Step B: Mount the Router (`app.js`)
```javascript
const express = require('express');
const app = express();
const usersRouter = require('./routes/users');

// Mount the router at a specific base path
app.use('/api/users', usersRouter);

app.listen(3000);
```
*Now the routes are accessible at `/api/users/` and `/api/users/:id`.*

---

## 3. Router-Level Middleware

You can add middleware that only runs for routes within that specific router.

```javascript
// routes/users.js
const express = require('express');
const router = express.Router();

// Middleware specific to this router
router.use((req, res, next) => {
  console.log('User API request received');
  next();
});

router.get('/', (req, res) => { /* ... */ });

module.exports = router;
```

---

## 4. Better Structure (MVC Pattern)

Usually, you separate the **logic** (controllers) from the **routing**.

**controllers/users.js**
```javascript
const getUsers = (req, res) => {
  res.send('Get Users Logic');
};

module.exports = { getUsers };
```

**routes/users.js**
```javascript
const express = require('express');
const router = express.Router();
const { getUsers } = require('../controllers/users');

router.get('/', getUsers);

module.exports = router;
```

## 5. Summary Table

| Feature | `app.METHOD()` | `router.METHOD()` |
| :--- | :--- | :--- |
| **Scope** | Global (entire app) | Local (only that router) |
| **Path** | Absolute path | Relative to mount point |
| **File** | Usually `app.js` | Separate files in `/routes` |
