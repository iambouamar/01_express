# Unit Testing Express.js with Jest & Supertest

Unit testing involves testing individual pieces of code (functions, middleware, controllers) in isolation to ensure they work correctly.

## 1. Setup

### Installation
```bash
npm install --save-dev jest supertest
```
*   **Jest**: The testing framework.
*   **Supertest**: Library for testing HTTP endpoints without starting the server.

### Configuration (`package.json`)
```json
{
  "scripts": {
    "test": "jest --watchAll"
  }
}
```

---

## 2. Basic Jest Syntax

```javascript
describe('Math Operations', () => {
  test('should add 2 + 2 correctly', () => {
    const sum = 2 + 2;
    expect(sum).toBe(4); // Matcher
  });

  it('should be truthy', () => {
    expect(true).toBeTruthy();
  });
});
```

---

## 3. Testing Middleware

Middleware functions are easy to test because they are just functions that take `req`, `res`, and `next`.

```javascript
const { myMiddleware } = require('../middleware');

describe('My Middleware', () => {
  let mockRequest = {};
  let mockResponse = {
    sendStatus: jest.fn() // Mock function
  };
  let nextFunction = jest.fn();

  it('should call next if authenticated', () => {
    mockRequest.authenticated = true;
    myMiddleware(mockRequest, mockResponse, nextFunction);
    
    expect(nextFunction).toHaveBeenCalled();
  });

  it('should send 401 if not authenticated', () => {
    mockRequest.authenticated = false;
    myMiddleware(mockRequest, mockResponse, nextFunction);
    
    expect(mockResponse.sendStatus).toHaveBeenCalledWith(401);
  });
});
```

---

## 4. Testing API Endpoints (Supertest)

To test routes, you export your `app` (without calling `app.listen()`).

**app.js**
```javascript
const express = require('express');
const app = express();
app.get('/api/users', (req, res) => res.status(200).json([{ id: 1 }]));
module.exports = app;
```

**__tests__/users.test.js**
```javascript
const request = require('supertest');
const app = require('../app');

describe('GET /api/users', () => {
  it('should return 200 and a list of users', async () => {
    const response = await request(app).get('/api/users');
    
    expect(response.statusCode).toBe(200);
    expect(response.headers['content-type']).toMatch(/json/);
    expect(response.body).toEqual([{ id: 1 }]);
  });
});
```

---

## 5. Mocking Dependencies

Use `jest.mock()` to prevent tests from hitting a real database or external API.

```javascript
const User = require('../models/User');
jest.mock('../models/User'); // Mocks the entire module

test('should find users', async () => {
  // Setup the mock return value
  User.find.mockResolvedValue([{ username: 'bob' }]);
  
  const users = await User.find();
  expect(users[0].username).toBe('bob');
});
```

## 6. Summary Table

| Tool | Purpose |
| :--- | :--- |
| **`describe`** | Groups related tests together. |
| **`it` / `test`** | Defines an individual test case. |
| **`expect`** | Starts an assertion. |
| **`toBe`, `toEqual`** | Matchers to check values. |
| **`jest.fn()`** | Creates a "spy" or mock function to track calls. |
| **`supertest(app)`** | Simulates HTTP requests to your Express app. |
