# Express.js Cookies (`cookie-parser`)

Cookies are small pieces of data sent from a website and stored on the user's computer by the user's web browser. They are commonly used for authentication, user preferences, and tracking.

## 1. Installation

You need the `cookie-parser` middleware to handle cookies in Express easily.

```bash
npm install cookie-parser
```

## 2. Basic Setup

```javascript
const express = require('express');
const cookieParser = require('cookie-parser');
const app = express();

// Use the middleware (pass a secret for signed cookies)
app.use(cookieParser('your_secret_key_here'));

// ... routes
app.listen(3000);
```

---

## 3. Setting Cookies

Use `res.cookie(name, value, [options])` to set a cookie.

```javascript
app.get('/set-cookies', (req, res) => {
  // Simple cookie
  res.cookie('newUser', false);
  
  // Signed cookie (requires secret in cookieParser)
  res.cookie('userSession', 'abc-123', { signed: true });

  // Cookie with options
  res.cookie('isEmployee', true, { 
    maxAge: 1000 * 60 * 60 * 24, // 1 day in milliseconds
    httpOnly: true, // Prevent client-side JS access (security)
    secure: true // Only send over HTTPS
  });

  res.send('You got the cookies!');
});
```

### Common Options
| Option | Description |
| :--- | :--- |
| `maxAge` | Expiry time in milliseconds. |
| `httpOnly` | If true, cookie is not accessible via `document.cookie` (XSS protection). |
| `secure` | If true, cookie is sent only over HTTPS. |
| `signed` | If true, creates a signed cookie (prevents tampering). |

---

## 4. Reading Cookies

The `cookie-parser` middleware populates `req.cookies` and `req.signedCookies`.

```javascript
app.get('/read-cookies', (req, res) => {
  // Regular cookies
  const cookies = req.cookies;
  
  // Signed cookies (validated using the secret)
  const signedCookies = req.signedCookies;
  
  console.log('Unsigned:', cookies);
  console.log('Signed:', signedCookies);
  
  res.json({ cookies, signedCookies });
});
```
*Note: If a signed cookie has been tampered with, it will not appear in `req.signedCookies`.*

---

## 5. Clearing Cookies

Use `res.clearCookie(name)` to remove a cookie.

```javascript
app.get('/logout', (req, res) => {
  res.clearCookie('newUser');
  res.clearCookie('userSession');
  res.send('Cookies cleared');
});
```