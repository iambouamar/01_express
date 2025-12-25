# Express.js with MongoDB (`mongoose`)

MongoDB is a popular NoSQL database that works well with Node.js. `mongoose` is an Object Data Modeling (ODM) library that makes interacting with MongoDB easier by providing a schema-based solution.

## 1. Installation

```bash
npm install mongoose
```

## 2. Connecting to Database

Establish a connection in your main file (`app.js` or `index.js`).

```javascript
const mongoose = require('mongoose');

// Connection String (from MongoDB Atlas or Local)
const dbURI = 'mongodb://localhost:27017/my_database'; 

mongoose.connect(dbURI)
  .then((result) => console.log('Connected to DB'))
  .catch((err) => console.log(err));
```

---

## 3. Schemas & Models

A **Schema** defines the structure of the document. A **Model** wraps the schema and provides an interface to communicate with a database collection.

**models/blog.js**
```javascript
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

// 1. Define the Schema
const blogSchema = new Schema({
  title: {
    type: String,
    required: true
  },
  snippet: {
    type: String,
    required: true
  },
  body: {
    type: String,
    required: true
  }
}, { timestamps: true }); // Automatically adds createdAt & updatedAt

// 2. Create the Model
// 'Blog' will look for the 'blogs' collection in the DB
const Blog = mongoose.model('Blog', blogSchema);

module.exports = Blog;
```

---

## 4. Basic Operations

### Saving Data (Create)
```javascript
const Blog = require('./models/blog');

app.get('/add-blog', (req, res) => {
  const blog = new Blog({
    title: 'New Blog',
    snippet: 'About my new blog',
    body: 'More content here...'
  });

  blog.save()
    .then((result) => res.send(result))
    .catch((err) => console.log(err));
});
```

### Fetching Data (Read)
```javascript
// Get all blogs
app.get('/all-blogs', (req, res) => {
  Blog.find()
    .then((result) => res.send(result))
    .catch((err) => console.log(err));
});

// Get single blog by ID
app.get('/single-blog', (req, res) => {
  Blog.findById('653a...') 
    .then((result) => res.send(result))
    .catch((err) => console.log(err));
});
```

### Deleting Data (Delete)
```javascript
app.delete('/blogs/:id', (req, res) => {
  const id = req.params.id;
  
  Blog.findByIdAndDelete(id)
    .then(result => {
      // AJAX request from frontend usually expects JSON response redirect
      res.json({ redirect: '/blogs' });
    })
    .catch(err => console.log(err));
});
```
