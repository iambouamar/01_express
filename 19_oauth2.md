# Express.js OAuth2 Authentication

OAuth2 allows users to log in using their accounts from other platforms (Discord, Google, GitHub, etc.) without sharing their password with your application.

## 1. Core Concepts

*   **Client ID & Client Secret**: Unique identifiers provided by the platform (e.g., Discord Developer Portal).
*   **Redirect URI (Callback URL)**: The URL the provider sends the user back to after they authorize your app.
*   **Scopes**: Permissions your app requests (e.g., `identify`, `email`, `guilds`).
*   **Verification Callback**: The function where you handle the user data returned by the provider and save/find the user in your DB.

## 2. Setup (Discord Example)

### Installation
```bash
npm install passport passport-discord
```

### Strategy Configuration (`config/passport.js`)
```javascript
const passport = require('passport');
const DiscordStrategy = require('passport-discord').Strategy;
const User = require('../models/User');

passport.use(new DiscordStrategy({
    clientID: process.env.DISCORD_CLIENT_ID,
    clientSecret: process.env.DISCORD_CLIENT_SECRET,
    callbackURL: 'http://localhost:3000/api/auth/discord/redirect',
    scope: ['identify', 'email']
}, async (accessToken, refreshToken, profile, done) => {
    try {
        // profile contains user data from Discord
        let user = await User.findOne({ discordId: profile.id });
        
        if (!user) {
            // Create new user if they don't exist
            user = await User.create({
                username: profile.username,
                discordId: profile.id,
                email: profile.email
            });
        }
        return done(null, user);
    } catch (err) {
        return done(err, null);
    }
}));
```

---

## 3. Routes

You need two routes: one to start the process and one for the callback.

```javascript
// 1. Kick off the authentication flow
app.get('/api/auth/discord', passport.authenticate('discord'));

// 2. The callback route (must match the Redirect URI in dev portal)
app.get('/api/auth/discord/redirect', 
    passport.authenticate('discord', { failureRedirect: '/login' }),
    (req, res) => {
        // Success! User is now in req.user
        res.redirect('/dashboard');
    }
);
```

---

## 4. Understanding Tokens

*   **Access Token**: Used to make requests to the provider's API on behalf of the user.
*   **Refresh Token**: Used to get a new access token when the current one expires without requiring the user to log in again.

## 5. Summary Table

| Term | Role |
| :--- | :--- |
| **Strategy** | Provider-specific logic (Passport-Discord, Passport-Google). |
| **ClientID** | Public identifier for your app. |
| **ClientSecret** | Private key for your app (keep it in `.env`). |
| **Scope** | What data you are allowed to see. |
| **profile** | The normalized user data returned by Passport. |
