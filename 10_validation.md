# Express.js Validation (express-validator)

Validation ensures that the data sent to the server meets specific criteria before processing it. `express-validator` is a set of express.js middlewares that wraps validator.js.

## 1. Installation

```bash
npm install express-validator
```

## 2. Basic Setup

Import `body` and `validationResult` from the package.

```javascript
const { body, validationResult } = require('express-validator');

app.post(
  '/user',
  // 1. Validation Rules
  [
    body('username').isEmail().withMessage('Enter a valid email'),
    body('password').isLength({ min: 5 }).withMessage('Password must be at least 5 chars long'),
  ],
  (req, res) => {
    // 2. Check for Errors
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }

    // 3. Process valid data
    res.send('User is valid!');
  }
);
```

---

## 3. Common Validators

| Validator | Description |
| :--- | :--- |
| `.isEmail()` | Checks if valid email |
| `.isLength({ min, max })` | Checks string length |
| `.isNumeric()` | Checks if contains only numbers |
| `.isAlpha()` | Checks if contains only letters |
| `.trim()` | Sanitizer: removes whitespace from both ends |
| `.escape()` | Sanitizer: replaces characters `<, >, &, ', ", /` with HTML entities |
| `.normalizeEmail()` | Sanitizer: canonicalizes an email address |

---

## 4. Custom Validation

You can write your own logic for complex checks (e.g., checking if an email already exists in a DB).

```javascript
body('email').custom(value => {
  return User.findByEmail(value).then(user => {
    if (user) {
      return Promise.reject('E-mail already in use');
    }
  });
})
```

## 5. Sanitization

Sanitization cleans the data (e.g., removing extra spaces) before it reaches your logic.

```javascript
app.post('/comment', [
  body('text')
    .trim()
    .escape()
    .notEmpty().withMessage('Comment cannot be empty')
], (req, res) => {
  // req.body.text is now trimmed and escaped
});
```

## 6. Schema-based Validation

For large forms, you can define validation as an object.

```javascript
const { checkSchema } = require('express-validator');

app.post('/register', checkSchema({
  username: {
    isEmail: true,
    errorMessage: 'Invalid email'
  },
  password: {
    isLength: {
      options: { min: 8 },
      errorMessage: 'Password should be at least 8 chars'
    }
  }
}), (req, res) => {
  // ...
});
```
