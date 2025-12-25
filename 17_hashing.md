# Password Hashing (`bcrypt`)

Storing passwords in plain text is a massive security risk. Hashing is a one-way process that transforms a password into a fixed-length string of characters, making it impossible to retrieve the original password.

## 1. Installation

```bash
npm install bcrypt
```

## 2. Key Concepts

*   **Hashing**: A one-way function. You cannot "un-hash" a password.
*   **Salting**: Adding a unique, random string to the password before hashing. This ensures that the same password results in a different hash for every user.
*   **Cost Factor (Salt Rounds)**: Determines how many times the hashing algorithm is applied. A higher number is more secure but slower. Standard is `10`.

---

## 3. Hashing a Password (Registration)

When a user signs up, hash their password before saving it to the database.

```javascript
const bcrypt = require('bcrypt');

const registerUser = async (username, plainTextPassword) => {
  try {
    // 1. Generate a salt
    const saltRounds = 10;
    const salt = await bcrypt.genSalt(saltRounds);

    // 2. Hash the password using the salt
    const hashedPassword = await bcrypt.hash(plainTextPassword, salt);

    // 3. Save to DB
    // const user = new User({ username, password: hashedPassword });
    // await user.save();
    
    console.log('Hashed Password:', hashedPassword);
  } catch (err) {
    console.error(err);
  }
};
```

---

## 4. Comparing Passwords (Login)

When a user logs in, you compare the entered password with the hashed password stored in the database.

```javascript
const loginUser = async (plainTextPassword, storedHash) => {
  try {
    // bcrypt.compare handles extracting the salt from the hash automatically
    const isMatch = await bcrypt.compare(plainTextPassword, storedHash);

    if (isMatch) {
      console.log('Login successful!');
    } else {
      console.log('Invalid credentials');
    }
  } catch (err) {
    console.error(err);
  }
};
```

---

## 5. Using Mongoose Middleware (Hooks)

You can automate the hashing process using Mongoose `pre-save` hooks.

```javascript
// models/user.js
const userSchema = new mongoose.Schema({ /* ... */ });

userSchema.pre('save', async function(next) {
  // Only hash the password if it has been modified (or is new)
  if (!this.isModified('password')) return next();

  try {
    const salt = await bcrypt.genSalt(10);
    this.password = await bcrypt.hash(this.password, salt);
    next();
  } catch (err) {
    next(err);
  }
});
```

## 6. Summary

*   **Never** store plain-text passwords.
*   **Always** use a library like `bcrypt`.
*   **Always** salt your hashes.
*   Use **asynchronous** methods (`bcrypt.hash`, `bcrypt.compare`) to avoid blocking the event loop.
