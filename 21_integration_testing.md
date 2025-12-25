# Integration & E2E Testing

Integration and End-to-End (E2E) testing verify that different parts of your application work together as a whole, including the database and middleware.

## 1. Unit vs. Integration vs. E2E

| Type | Focus | Mocking | Complexity |
| :--- | :--- | :--- | :--- |
| **Unit** | Single function/logic. | High (Mock DB, Mock Req/Res). | Low |
| **Integration** | Multiple units working together (e.g., Route + Middleware). | Medium. | Medium |
| **E2E** | Full application flow (Request → DB → Response). | Low/None (Use Test DB). | High |

---

## 2. Setting Up a Test Database

You should never run integration tests on your production or local development database.

```javascript
const mongoose = require('mongoose');

beforeAll(async () => {
  // Connect to a dedicated test database
  const url = 'mongodb://localhost:27017/test_db';
  await mongoose.connect(url);
});

afterAll(async () => {
  // Cleanup: Delete everything and close connection
  await mongoose.connection.db.dropDatabase();
  await mongoose.connection.close();
});
```

---

## 3. Writing an Integration Test (Real DB)

In this example, we test the registration flow from the HTTP request down to the database record.

```javascript
const request = require('supertest');
const app = require('../app'); // Exported express app
const User = require('../models/User');

describe('User Registration Flow', () => {
  
  it('should create a user in the database', async () => {
    const userData = { username: 'testuser', password: 'password123' };
    
    // 1. Make the request
    const response = await request(app)
      .post('/api/register')
      .send(userData);
    
    // 2. Assert HTTP Response
    expect(response.statusCode).toBe(201);
    
    // 3. Assert Database State (The "Integration" part)
    const userInDb = await User.findOne({ username: 'testuser' });
    expect(userInDb).toBeDefined();
    expect(userInDb.username).toBe('testuser');
  });

});
```

---

## 4. Complex E2E Scenarios

Testing a multi-step process like **Register → Login → Access Profile**.

```javascript
describe('E2E Authentication Scenario', () => {
  let agent; // Supertest agent maintains cookies/session

  beforeAll(() => {
    agent = request.agent(app);
  });

  it('should register, login, and get profile', async () => {
    // 1. Register
    await agent.post('/api/register').send({ username: 'nina', password: '123' });

    // 2. Login (Sets session cookie in agent)
    const loginRes = await agent.post('/api/login').send({ username: 'nina', password: '123' });
    expect(loginRes.statusCode).toBe(200);

    // 3. Access Protected Route (Uses cookie from login)
    const profileRes = await agent.get('/api/profile');
    expect(profileRes.statusCode).toBe(200);
    expect(profileRes.body.username).toBe('nina');
  });
});
```

## 5. Summary Table

| Tool | Role in Integration Testing |
| :--- | :--- |
| **`request.agent(app)`** | Maintains session/cookies across multiple requests. |
| **`beforeAll` / `afterAll`** | Essential for setting up and tearing down the test database. |
| **`mongoose.connection`** | Used to drop the database after tests to ensure a clean state. |
| **No Mocks** | In true E2E, we avoid `jest.mock()` to test the actual logic. |
