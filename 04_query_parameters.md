# Express.js #4 - Query Parameters

**Source:** [Express JS #4 - Query Parameters](https://www.youtube.com/watch?v=--TQwiNIw28)

## Key Concepts

### 1. What are Query Parameters?
Query parameters are optional key-value pairs that appear after a `?` in the URL. They are often used for filtering, sorting, or pagination.
*Example:* `/api/users?filter=username&value=an`

### 2. Accessing Query Parameters
Express automatically parses query strings and makes them available in the `req.query` object.

```javascript
app.get('/api/users', (req, res) => {
    console.log(req.query); // { filter: 'username', value: 'an' }
});
```

### 3. Implementing Filtering
You can use these parameters to dynamically filter your data sets.

---

## Code Example

```javascript
const express = require('express');
const app = express();

const users = [
    { id: 1, username: 'anson', displayName: 'Anson' },
    { id: 2, username: 'jack', displayName: 'Jack' },
    { id: 3, username: 'adam', displayName: 'Adam' }
];

app.get('/api/users', (req, res) => {
    const { filter, value } = req.query;

    // If both query params are present, filter the results
    if (filter && value) {
        return res.send(
            users.filter((user) => user[filter].toLowerCase().includes(value.toLowerCase()))
        );
    }

    // Otherwise, return all users
    return res.send(users);
});

app.listen(3000);
```

### Important Notes
- **Multiple Values**: If a key is repeated (`?name=a&name=b`), `req.query.name` becomes an array `['a', 'b']`.
- **Logic**: Always validate or provide defaults for query parameters to prevent server errors.
