# Express.js #2 - Get Requests

**Source:** [Express JS #2 - Get Requests](https://www.youtube.com/watch?v=yovtVA7Mz94)

## Key Concepts

### 1. Defining a GET Route
The `app.get()` method is used to handle GET requests. It takes a path and a callback function (request handler).

```javascript
app.get('/api/users', (request, response) => {
    // Handler logic
});
```

### 2. The Request (`req`) and Response (`res`) Objects
- **`request`**: Contains information about the HTTP request (headers, query params, etc.).
- **`response`**: Used to send back the desired HTTP response.

### 3. Sending Responses
- `res.send()`: Sends a response of various types (String, Buffer, Object, Array). Express automatically sets the `Content-Type`.
- `res.status()`: Sets the HTTP status code (default is 200).

```javascript
app.get('/api/users', (req, res) => {
    res.send([
        { id: 1, username: 'anson', displayName: 'Anson' },
        { id: 2, username: 'jack', displayName: 'Jack' }
    ]);
});
```

### 4. Route Handling Order
Express matches routes in the order they are defined. If multiple routes match, the first one encountered is executed.

---

## Code Example

```javascript
const express = require('express');
const app = express();

const users = [
    { id: 1, username: 'anson', displayName: 'Anson' },
    { id: 2, username: 'jack', displayName: 'Jack' }
];

app.get('/', (req, res) => {
    res.status(200).send({ msg: "Hello!" });
});

app.get('/api/users', (req, res) => {
    res.send(users);
});

app.listen(3000, () => {
    console.log('Server is running on port 3000');
});
```
