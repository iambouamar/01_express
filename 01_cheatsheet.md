# Express.js 2024 Full Course Cheatsheet

**Source:** [Express JS Full Tutorial Playlist 2024](https://www.youtube.com/watch?v=P6RZfI8KDYc&list=PL_cUvD4qzbkwjmjy-KjbieZ8J9cGwxZpC)

## 1. Project Setup
```bash
npm init -y
npm install express express-validator cookie-parser express-session passport passport-local mongoose bcrypt
npm install -D nodemon jest supertest
```

## 2. Basic Server & Routing
```javascript
const express = require('express');
const app = express();
app.use(express.json());

// Routes
app.get('/api/users', (req, res) => res.send(users));
app.post('/api/users', (req, res) => {
  const newUser = req.body;
  res.status(201).send(newUser);
});

// Route Params: /api/users/1
app.get('/api/users/:id', (req, res) => {
  const { id } = req.params;
  res.send(users.find(u => u.id == id));
});

// Query Params: /api/users?filter=name&value=anson
app.get('/api/users', (req, res) => {
  const { filter, value } = req.query;
  // logic...
});
```

## 3. Middleware
```javascript
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
};
app.use(logger); // Global
```

## 4. Validation (express-validator)
```javascript
const { body, validationResult, matchedData } = require('express-validator');

app.post('/api/users', 
  body('username').isString().notEmpty(),
  (req, res) => {
    const result = validationResult(req);
    if (!result.isEmpty()) return res.status(400).send(result.array());
    const data = matchedData(req);
    // ...
});
```

## 5. Cookies & Sessions
```javascript
const cookieParser = require('cookie-parser');
const session = require('express-session');

app.use(cookieParser('hello-world')); // signed cookies
app.use(session({
  secret: 'secret-key',
  saveUninitialized: false,
  resave: false,
  cookie: { maxAge: 60000 * 60 }
}));

// Setting a cookie
res.cookie('name', 'value', { maxAge: 900000, httpOnly: true, signed: true });
```

## 6. Authentication (Passport.js)
```javascript
const passport = require('passport');
const Strategy = require('passport-local').Strategy;

passport.use(new Strategy((username, password, done) => {
  // logic to find user and verify password
}));

passport.serializeUser((user, done) => done(null, user.id));
passport.deserializeUser((id, done) => { /* find user by id */ });

app.use(passport.initialize());
app.use(passport.session());

app.post('/api/auth', passport.authenticate('local'), (req, res) => res.sendStatus(200));
```

## 7. Databases (MongoDB & Mongoose)
```javascript
const mongoose = require('mongoose');
mongoose.connect('mongodb://localhost/test_db');

const UserSchema = new mongoose.Schema({
  username: { type: String, required: true, unique: true },
  password: { type: String, required: true }
});
const User = mongoose.model('User', UserSchema);
```

## 8. Password Hashing (Bcrypt)
```javascript
const bcrypt = require('bcrypt');

// Hashing
const hashedPassword = await bcrypt.hash(plainPassword, 10);

// Comparing
const isMatch = await bcrypt.compare(plainPassword, hashedPassword);
```

## 9. Testing (Jest & Supertest)
```javascript
// __tests__/users.test.js
const request = require('supertest');
const app = require('../app');

describe('GET /api/users', () => {
  it('should return all users', async () => {
    const res = await request(app).get('/api/users');
    expect(res.statusCode).toBe(200);
    expect(res.body).toBeInstanceOf(Array);
  });
});
```