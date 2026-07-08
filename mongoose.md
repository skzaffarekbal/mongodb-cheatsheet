# Mongoose Cheat Sheet

Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js. It helps you define schemas, validate data, and work with MongoDB in a cleaner way.

## 1. Install Mongoose

```bash
npm install mongoose
```

## 2. Connect to MongoDB

```javascript
const mongoose = require("mongoose");

async function connectDB() {
  await mongoose.connect("mongodb://127.0.0.1:27017/mydb");
  console.log("MongoDB connected");
}

connectDB();
```

## 3. Basic Concepts

- Schema: defines the structure of the document
- Model: gives you a MongoDB collection interface
- Document: a single record created from a model

```javascript
const userSchema = new mongoose.Schema({
  name: String,
  age: Number,
  email: String
});

const User = mongoose.model("User", userSchema);
```

## 4. Create a Document

```javascript
const user = new User({
  name: "Alice",
  age: 25,
  email: "alice@example.com"
});

await user.save();
```

## 5. Insert Many Documents

```javascript
await User.insertMany([
  { name: "Bob", age: 30, email: "bob@example.com" },
  { name: "Charlie", age: 35, email: "charlie@example.com" }
]);
```

## 6. Read Documents

```javascript
// Find all documents
const users = await User.find();

// Find one document
const user = await User.findOne({ name: "Alice" });

// Find by id
const userById = await User.findById("64abc123...");
```

## 7. Select Specific Fields

```javascript
// Only show name and email
const users = await User.find({}, "name email");

// Exclude _id
const users = await User.find({}, { name: 1, email: 1, _id: 0 });
```

## 8. Query Operators

```javascript
await User.find({ age: { $gte: 25 } });
await User.find({ age: { $gt: 25 } });
await User.find({ age: { $lt: 30 } });
await User.find({ name: { $in: ["Alice", "Bob"] } });
await User.find({ name: { $nin: ["Alice", "Bob"] } });
await User.find({ email: { $exists: true } });
await User.find({ name: { $regex: "^A", $options: "i" } });
```

## 9. Logical Operators

```javascript
await User.find({ $and: [{ age: 25 }, { name: "Alice" }] });
await User.find({ $or: [{ age: 20 }, { name: "Bob" }] });
await User.find({ age: { $not: { $gte: 25 } } });
```

## 10. Sort, Limit, Skip

```javascript
await User.find().sort({ age: 1 });
await User.find().limit(3);
await User.find().skip(2).limit(3);
```

## 11. Update Documents

```javascript
// Update one document
await User.updateOne({ name: "Alice" }, { $set: { age: 26 } });

// Update many documents
await User.updateMany({ age: { $lt: 25 } }, { $set: { status: "new" } });

// Find and update, returning the new document
const updatedUser = await User.findByIdAndUpdate(
  "64abc123...",
  { $set: { age: 27 } },
  { new: true }
);
```

## 12. Delete Documents

```javascript
await User.deleteOne({ name: "Alice" });
await User.deleteMany({ age: { $lt: 20 } });
await User.findByIdAndDelete("64abc123...");
```

## 13. Schema Types and Options

```javascript
const userSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  age: { type: Number, min: 0, max: 120 },
  email: { type: String, required: true, unique: true },
  active: { type: Boolean, default: true },
  role: { type: String, enum: ["user", "admin"] }
});
```

## 14. Validation

```javascript
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, "Name is required"],
    minlength: 2,
    maxlength: 50
  },
  email: {
    type: String,
    required: true,
    match: /@/,
    lowercase: true
  }
});
```

## 15. Custom Validation

```javascript
const userSchema = new mongoose.Schema({
  age: {
    type: Number,
    validate: {
      validator: function (value) {
        return value >= 18;
      },
      message: "Age must be 18 or above"
    }
  }
});
```

## 16. Default Values

```javascript
const productSchema = new mongoose.Schema({
  name: String,
  price: { type: Number, default: 0 },
  createdAt: { type: Date, default: Date.now }
});
```

## 17. Middleware (Hooks)

```javascript
userSchema.pre("save", function (next) {
  this.name = this.name.toUpperCase();
  next();
});

userSchema.post("save", function (doc) {
  console.log("User saved", doc.name);
});
```

## 18. Virtual Fields

```javascript
userSchema.virtual("fullName").get(function () {
  return `${this.name} ${this.lastName}`;
});
```

## 19. Instance Methods

```javascript
userSchema.methods.greet = function () {
  return `Hello ${this.name}`;
};

const user = await User.findOne({ name: "Alice" });
console.log(user.greet());
```

## 20. Static Methods

```javascript
userSchema.statics.findByEmail = function (email) {
  return this.find({ email });
};

const user = await User.findByEmail("alice@example.com");
```

## 21. Timestamps

```javascript
const userSchema = new mongoose.Schema(
  {
    name: String
  },
  { timestamps: true }
);
```

## 22. Indexes

```javascript
userSchema.index({ email: 1 }, { unique: true });
userSchema.index({ name: 1, age: -1 });
```

## 23. Populate (Reference Documents)

```javascript
const authorSchema = new mongoose.Schema({ name: String });
const postSchema = new mongoose.Schema({
  title: String,
  author: { type: mongoose.Schema.Types.ObjectId, ref: "Author" }
});

const Author = mongoose.model("Author", authorSchema);
const Post = mongoose.model("Post", postSchema);

const post = await Post.findById("64abc123...").populate("author");
```

## 24. Aggregation Pipeline

```javascript
const result = await User.aggregate([
  { $match: { age: { $gte: 25 } } },
  { $group: { _id: "$age", count: { $sum: 1 } } },
  { $sort: { count: -1 } }
]);
```

## 25. Transactions

```javascript
const session = await mongoose.startSession();
session.startTransaction();

try {
  await User.updateOne({ name: "Alice" }, { $set: { age: 30 } }, { session });
  await Post.create([{ title: "New Post" }], { session });
  await session.commitTransaction();
} catch (error) {
  await session.abortTransaction();
  throw error;
} finally {
  session.endSession();
}
```

## 26. Lean Queries

```javascript
const users = await User.find().lean();
// Returns plain JavaScript objects instead of Mongoose documents.
```

## 27. Soft Delete Pattern

```javascript
const userSchema = new mongoose.Schema({
  name: String,
  deletedAt: { type: Date, default: null }
});

await User.updateOne({ _id: id }, { $set: { deletedAt: new Date() } });
```

## 28. Useful Tips for Freshers

- Use `async/await` for database operations.
- Always handle errors with `try/catch`.
- Use `findOne()` when you need a single record.
- Use `populate()` for related data.
- Add indexes for fields you query often.
- Use validation to keep your data clean.

## 29. Common Mongoose Shortcut Summary

```javascript
const User = mongoose.model("User", userSchema);

await User.create({ name: "Dana", age: 28 });
await User.find();
await User.findOne({ name: "Dana" });
await User.findByIdAndUpdate(id, { $set: { age: 29 } }, { new: true });
await User.findByIdAndDelete(id);
```
