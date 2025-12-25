# Express.js Authentication (Passport.js)

Passport is authentication middleware for Node.js. It is extremely flexible and modular, allowing you to drop in different "strategies" (e.g., Username/Password, Google, Facebook, GitHub).

## 1. Core Concepts

*   **Strategies**: Plugins that handle specific authentication logic (e.g., `passport-local`, `passport-google-oauth20`).
*   **Serialization**: Determines what data is stored in the session (usually just the user ID).
*   **Deserialization**: Uses the stored session data (ID) to fetch the full user object on every request.

## 2. Installation

```bash
npm install passport passport-local
```
*(Note: `passport-local` is for username/password login. Install other packages for OAuth).*

## 3. Basic Configuration (`config/passport.js`)

You typically configure Passport in a separate file.

```javascript
const passport = require('passport');
const LocalStrategy = require('passport-local').Strategy;
const User = require('./models/user'); // Your DB Model

// 1. Define the Strategy
passport.use(new LocalStrategy(
  (username, password, done) => {
    // Logic to find user in DB
    User.findOne({ username: username }, (err, user) => {
      if (err) return done(err);
      if (!user) return done(null, false, { message: 'Incorrect username.' });
      
      // Verify Password (assuming verifyPassword method exists on User model)
      if (!user.verifyPassword(password)) {
        return done(null, false, { message: 'Incorrect password.' });
      }
      
      // Success
      return done(null, user);
    });
  }
));

// 2. Serialize User (Store ID in session)
passport.serializeUser((user, done) => {
  done(null, user.id);
});

// 3. Deserialize User (Fetch user from DB using ID)
passport.deserializeUser((id, done) => {
  User.findById(id, (err, user) => {
    done(err, user);
  });
});
```

## 4. Initialize Middleware (`app.js`)

Must be used **after** `express-session` middleware.

```javascript
const passport = require('passport');
require('./config/passport'); // Import the config

app.use(session({ /* session config */ })); // See previous cheatsheet

// Initialize Passport
app.use(passport.initialize());
app.use(passport.session());

// Now 'req.user' is available in routes if logged in!
```

## 5. Routes

### Login Route
```javascript
app.post('/login', 
  passport.authenticate('local', { 
    successRedirect: '/dashboard',
    failureRedirect: '/login',
    failureFlash: true // Optional: requires connect-flash
  })
);
```

### Protection Middleware
```javascript
const ensureAuth = (req, res, next) => {
  // Passport adds .isAuthenticated() to the request object
  if (req.isAuthenticated()) {
    return next();
  }
  res.redirect('/login');
};

app.get('/dashboard', ensureAuth, (req, res) => {
  res.render('dashboard', { user: req.user });
});
```

### Logout
```javascript
app.get('/logout', (req, res, next) => {
  req.logout((err) => {
    if (err) return next(err);
    res.redirect('/');
  });
});
```
