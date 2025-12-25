# Express.js #5 - POST Requests

**Source:** [Express JS #5 - POST Requests](https://www.youtube.com/watch?v=V2_lSMpp2b8)

## Key Concepts

### 1. Handling POST Requests
`app.post()` is used to create new resources. Unlike GET requests, data is sent in the **request body**.

### 2. Built-in Middleware for JSON
By default, Express does not parse the body of incoming requests. You must use the `express.json()` middleware to handle JSON data.

```javascript
app.use(express.json());
```

### 3. Accessing the Body
Once the middleware is configured, the data is available in `req.body`.

### 4. Sending Status Codes
When a resource is successfully created, it is standard practice to return a `201 Created` status code.

---

## Code Example

```javascript
const express = require('express');
const app = express();

// Essential: Middleware to parse JSON
app.use(express.json());

const users = [
    { id: 1, username: 'anson', displayName: 'Anson' },
    { id: 2, username: 'jack', displayName: 'Jack' }
];

app.post('/api/users', (req, res) => {
    const { body } = req;
    
    // Logic to create a new user
    const newUser = { id: users[users.length - 1].id + 1, ...body };
    users.push(newUser);
    
    // Return 201 status and the new resource
    return res.status(201).send(newUser);
});

app.listen(3000);
```

### Workflow Summary
1. Client sends a **POST** request with JSON data.
2. `express.json()` middleware parses the raw string into a JavaScript object.
3. The handler accesses `req.body`.
4. The server processes the data and sends a response (usually `201`).
