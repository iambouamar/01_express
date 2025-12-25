# Express.js #8 - DELETE Requests

**Source:** [Express JS #8 - DELETE Requests](https://www.youtube.com/watch?v=W6OC0GCroJY)

## Key Concepts

### 1. What is a DELETE Request?
`DELETE` is used to remove a specific resource from the server. It typically targets a resource using an ID in the route parameters.

### 2. Implementation Logic
1. Extract the ID from `req.params`.
2. Find the index of the resource in your data collection.
3. If not found, return `404 Not Found` (though some implementations return `204` or `200` regardless).
4. Remove the item from the collection.
5. Return a `200 OK` or `204 No Content` status.

---

## Code Example

```javascript
const express = require('express');
const app = express();

let users = [
    { id: 1, username: 'anson', displayName: 'Anson' },
    { id: 2, username: 'jack', displayName: 'Jack' },
    { id: 3, username: 'adam', displayName: 'Adam' }
];

app.delete('/api/users/:id', (req, res) => {
    const { params: { id } } = req;
    const parseId = parseInt(id);

    if (isNaN(parseId)) return res.sendStatus(400);

    const findUserIndex = users.findIndex((user) => user.id === parseId);
    
    if (findUserIndex === -1) return res.sendStatus(404);

    // Remove the user from the array
    users.splice(findUserIndex, 1);
    
    return res.sendStatus(200);
});

app.listen(3000);
```

### Tips
- **Splice**: `array.splice(index, 1)` is the common way to remove an element by index in JavaScript.
- **Filtering Alternative**: You could also use `users = users.filter(u => u.id !== parseId)`, but be careful with global scope and references.
- **Idempotency**: DELETE is considered idempotent; calling it multiple times for the same resource should result in the same state (the resource is gone).
