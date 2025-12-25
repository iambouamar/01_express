# Express.js #7 - PATCH Requests

**Source:** [Express JS #7 - PATCH Requests](https://www.youtube.com/watch?v=syLN3ibJUmg)

## Key Concepts

### 1. What is a PATCH Request?
`PATCH` is used for **partial updates** of a resource. Unlike `PUT`, which replaces the entire resource, `PATCH` only modifies the specific fields provided in the request body.

### 2. PUT vs. PATCH
- **PUT**: "Here is the new version of the user." (Send all fields)
- **PATCH**: "Here are the fields that changed for this user." (Send only modified fields)

### 3. Implementation Logic
1. Identify the resource (usually via ID in `req.params`).
2. Validate the ID and find the resource index.
3. Merge the existing resource data with the new data from `req.body`.
4. Update the storage and return a success status (`200 OK` or `204 No Content`).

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

app.patch('/api/users/:id', (req, res) => {
    const { body, params: { id } } = req;
    const parseId = parseInt(id);
    
    if (isNaN(parseId)) return res.sendStatus(400);

    const findUserIndex = users.findIndex((user) => user.id === parseId);
    if (findUserIndex === -1) return res.sendStatus(404);

    // Update only the fields provided in the body
    users[findUserIndex] = { ...users[findUserIndex], ...body };
    
    return res.sendStatus(200);
});

app.listen(3000);
```

### Tips
- Use the spread operator `{ ...oldData, ...newData }` for easy merging.
- Ensure you don't accidentally overwrite the `id` field if it's sent in the body.
