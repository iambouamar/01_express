# Express.js Middleware

Middleware functions are code that runs **between** the request and the response.

## 1. What can Middleware do?
- Execute any code.
- Modify the request (`req`) and response (`res`) objects.
- End the request-response cycle.
- Call the next middleware in the stack using `next()`.

### Practical Example: Validation Middleware
This middleware (`resolveIndexByUserId`) validates a user ID and attaches the found index to the request object.

```javascript
const resolveIndexByUserId = (request, response, next) => {
  const {
    params: { id },
  } = request;
  
  const parsedId = parseInt(id);
  if (isNaN(parsedId)) return response.sendStatus(400);
  
  const findUserIndex = mockUsers.findIndex((user) => user.id === parsedId);
  if (findUserIndex === -1) return response.sendStatus(404);
  
  // Attaching data to the request object for later use
  request.findUserIndex = findUserIndex;
  next();
};
```

### Usage in Routes
You can use this middleware in any route that requires finding a user by ID:

```javascript
app.put("/api/users/:id", resolveIndexByUserId, (request, response) => {
  const { body, findUserIndex } = request;
  
  // findUserIndex was attached by the middleware above
  mockUsers[findUserIndex] = { id: parsedId, ...body };
  
  return response.sendStatus(200);
});
```

---

## 2. Basic Application-Level Middleware
This middleware runs for **every** request.

```javascript
const express = require('express');
const app = express();

// 1. Define Middleware Function
const logger = (req, res, next) => {
  console.log('New Request Made:');
  console.log('Host: ', req.hostname);
  console.log('Path: ', req.path);
  console.log('Method: ', req.method);
  
  next(); // IMPORTANT: Move to the next middleware/route handler
};

// 2. Register Middleware (Global)
app.use(logger);

app.get('/', (req, res) => {
  res.send('Home Page');
});

app.listen(3000);
```

---

## 3. Middleware Order
Middleware is executed in the order it is defined with `app.use()`.

```javascript
app.use((req, res, next) => {
  console.log('First');
  next();
});

app.use((req, res, next) => {
  console.log('Second');
  next();
});

// If a route matches here, subsequent middleware might not run if response is sent.
app.get('/', (req, res) => {
  res.send('Done'); 
});
```

---

## 4. Third-Party Middleware (Example: `morgan`)
Pre-built middleware packages can save time. `morgan` is popular for logging.

### Installation
```bash
npm install morgan
```

### Usage
```javascript
const morgan = require('morgan');

// 'dev' is a pre-defined format string
app.use(morgan('dev')); 

app.get('/', (req, res) => {
  res.send('Check your console for logs');
});
```

---

## 5. Built-in Middleware
Express comes with some middleware out of the box.

- `express.static('folder_name')`: Serves static files (CSS, images, etc.).
- `express.urlencoded({ extended: true })`: Parses incoming request bodies (forms).

```javascript
// Serve files from 'public' folder
app.use(express.static('public'));

// Now accessing localhost:3000/styles.css looks in public/styles.css
```

---

## 6. Summary: The `next()` function
If you write custom middleware, you **must** call `next()` unless you send a response back to the client within that middleware. If you don't, the browser will hang.