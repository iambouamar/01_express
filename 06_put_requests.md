# Express.js #6 - PUT Requests

**Source:** [Express JS #6 - PUT Requests](https://www.youtube.com/watch?v=4NSoW679d1M)

## Key Concepts

### 1. What is a PUT Request?
`PUT` is used to update an **entire** resource. If the resource exists, it is replaced with the new data. If it doesn't exist, it can sometimes be created (depending on implementation), but usually in REST APIs, it's used for full updates.

### 2. Difference Between PUT and PATCH
- **PUT**: Replaces the entire resource. You should send all fields.
- **PATCH**: Partial update. You only send the fields you want to change.

### 3. Implementation Logic
1. Get the ID from `req.params`.
2. Find the index of the resource in your data (e.g., array).
3. If not found, return `404 Not Found`.
4. Update the resource using the data from `req.body`.
5. Return a `200 OK` or `204 No Content`.

---

## Code Example

```javascript
const express = require('express');
const app = express();
app.use(express.json());

let users = [
    { id: 1, username: 'anson', displayName: 'Anson' },
    { id: 2, username: 'jack', displayName: 'Jack' }
];

app.put('/api/users/:id', (req, res) => {
    const { body, params: { id } } = req;
    const parseId = parseInt(id);
    
    if (isNaN(parseId)) return res.sendStatus(400);

    const findUserIndex = users.findIndex((user) => user.id === parseId);
    
    if (findUserIndex === -1) return res.sendStatus(404);

    // Replace the entire user object
    users[findUserIndex] = { id: parseId, ...body };
    
    return res.sendStatus(200);
});

app.listen(3000);
```

### Best Practices
- **ID Integrity**: Ensure the ID in the body (if provided) matches the ID in the URL.
- **Validation**: Use middleware to ensure the request body contains all required fields for a full update.
