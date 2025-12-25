# Express.js #3 - Route Parameters

**Source:** [Express JS #3 - Route Parameters](https://www.youtube.com/watch?v=_87Ku_Ed3Cg)

## Key Concepts

### 1. What are Route Parameters?
Route parameters are named URL segments that are used to capture the values specified at their position in the URL. They are prefixed with a colon (`:`).

### 2. Accessing Parameters
Captured values are populated in the `req.params` object, with the name of the route parameter specified in the path as their respective keys.

```javascript
// URL: /api/users/123
app.get('/api/users/:id', (req, res) => {
    console.log(req.params.id); // "123"
});
```

### 3. Data Types
Values in `req.params` are always **strings**. If you need to perform numerical operations (like finding an ID in an array), you must parse them.

```javascript
const userId = parseInt(req.params.id);
if (isNaN(userId)) return res.status(400).send({ msg: "Bad Request. Invalid ID." });
```

### 4. Handling "Not Found"
When using parameters to fetch specific data, always handle the case where the resource does not exist.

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

app.get('/api/users/:id', (req, res) => {
    const parseId = parseInt(req.params.id);
    
    if (isNaN(parseId)) {
        return res.status(400).send({ msg: "Invalid ID" });
    }

    const findUser = users.find((user) => user.id === parseId);
    
    if (!findUser) {
        return res.status(404).send({ msg: "User not found" });
    }
    
    res.send(findUser);
});

app.listen(3000);
```
