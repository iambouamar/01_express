# Express.js Production Security

Before deploying your application, you must secure it against common web vulnerabilities.

## 1. Helmet (Secure HTTP Headers)

`helmet` helps you secure your Express apps by setting various HTTP headers. It's not a silver bullet, but it can help!

### Installation
```bash
npm install helmet
```

### Usage
```javascript
const helmet = require('helmet');

// Use this EARLY in your middleware stack
app.use(helmet());
```
*   **Hides `X-Powered-By`**: Hackers won't know you are using Express.
*   **Sets `Strict-Transport-Security`**: Enforces HTTPS.
*   **Sets `X-Content-Type-Options`**: Prevents MIME-sniffing.

---

## 2. CORS (Cross-Origin Resource Sharing)

If your frontend runs on a different domain/port (e.g., React on `localhost:3000`, Express on `localhost:5000`), you need CORS.

### Installation
```bash
npm install cors
```

### Usage
```javascript
const cors = require('cors');

// Allow ALL origins (Not recommended for production)
app.use(cors());

// Secure Configuration
app.use(cors({
  origin: 'https://my-frontend-app.com', // Only allow this domain
  methods: ['GET', 'POST'], // Only allow these methods
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```

---

## 3. Rate Limiting (Brute Force Protection)

Prevents users from spamming your API (e.g., trying to guess passwords).

### Installation
```bash
npm install express-rate-limit
```

### Usage
```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit each IP to 100 requests per `window` (here, per 15 minutes)
  message: 'Too many requests from this IP, please try again after 15 minutes'
});

// Apply to all requests
app.use(limiter);

// OR apply only to specific routes (e.g., login)
app.post('/api/login', limiter, (req, res) => { /* ... */ });
```

---

## 4. Environment Variables (`dotenv`)

**NEVER** commit secrets (API keys, DB passwords) to Git.

### Installation
```bash
npm install dotenv
```

### Usage
**Create a `.env` file:**
```env
PORT=3000
DB_URI=mongodb+srv://...
SESSION_SECRET=super_secret_key_123
```

**In `app.js` (at the very top):**
```javascript
require('dotenv').config();

const port = process.env.PORT || 3000;
console.log(process.env.DB_URI);
```

### `.gitignore`
Ensure `.env` is listed in your `.gitignore` file!

---

## 5. Summary Checklist

- [ ] **Helmet** used?
- [ ] **CORS** configured for specific domains?
- [ ] **Rate Limiting** applied to public routes?
- [ ] **Secrets** moved to `.env`?
- [ ] **Validation** (from cheat #10) implemented?
- [ ] **HTTPS** enabled (usually handled by provider like Heroku/AWS)?
