# MongoDB Cheat Sheet

## Connect

```bash
# Start MongoDB locally
mongod
# This starts the MongoDB server on your machine.

# Connect to local server
mongosh
# This opens the MongoDB shell so you can run commands.

# Connect to a remote database
mongosh "mongodb://username:password@host:27017/dbname"
# This connects you to a MongoDB server running somewhere else.
```

## Database → Collection → Document

```javascript
show dbs
# Shows all databases available on the server.

use mydb
# Selects or creates the database named mydb.

show collections
# Lists all collections inside the selected database.
```

## My Practice Commands

### Create Collection

```javascript
db.createCollection("users")
# Creates a collection named users inside the current database.
```

### Insert One Document

```javascript
db.users.insertOne({
  name: "John",
  age: 25,
  email: "john@yopmail.com",
  address: { street: "123 South St", city: "Chula Vista" },
  hobbies: ["Running", "Swimming"]
})
# Inserts a single document into the users collection.
```

### Insert Many Documents

```javascript
db.users.insertMany([
  {
    name: "Alice",
    age: 22,
    email: "alice@yopmail.com",
    address: { street: "89 North St", city: "New York" },
    hobbies: ["Drawing", "Cooking"]
  },
  {
    name: "Bob",
    age: 40,
    email: "bob@hotmail.com",
    address: { street: "22 Main St", city: "New York" },
    hobbies: ["Fishing", "Swimming"]
  },
  {
    name: "Angela",
    age: 35,
    email: "angela@gmail.com",
    address: { street: "56 North St", city: "Chula Vista" },
    hobbies: ["Yoga", "Reading"]
  },
  {
    name: "Kelvin",
    age: 28,
    email: "kelvin@yopmail.com",
    address: { street: "89 Main St", city: "New York" },
    hobbies: ["Surfing", "Climbing"]
  }
])
# Inserts multiple documents at once.
```

### Read / Find Documents

```javascript
// Find all documents
db.users.find()
// Returns all documents from the users collection.

// Show first 3 documents
db.users.find().limit(3)
// Limits the result to the first 3 matching records.

// Sort ascending by name
db.users.find().sort({ name: 1 }).limit(3)
// Sorts results by name from A to Z and shows the first 3.

// Sort descending by name
db.users.find().sort({ name: -1 }).limit(3)
// Sorts results by name from Z to A and shows the first 3.

// Sort by age and name
db.users.find().sort({ age: -1, name: -1 }).limit(3)
// Sorts by age descending, then by name descending.

// Skip 2 and show next 3
db.users.find().sort({ age: 1, name: -1 }).skip(2).limit(3)
// Skips the first 2 results and then shows the next 3.
```

### Basic Queries

```javascript
// Equal match
db.users.find({ name: "Alice" })
// Finds all users whose name is exactly Alice.

db.users.find({ age: 28 })
// Finds all users whose age is 28.

// Projection: 1 = include, 0 = exclude
db.users.find({}, { name: 1, _id: 0, age: 1 })
// Returns only the name and age fields, and hides the _id field.
```

### Comparison Operators

```javascript
db.users.find({ name: { $eq: "Alice" } })
// Finds documents where name equals Alice.

db.users.find({ name: { $ne: "Alice" } })
// Finds documents where name is not Alice.

db.users.find({ age: { $gte: 25 } })
// Finds users whose age is greater than or equal to 25.

db.users.find({ age: { $gt: 25 } })
// Finds users whose age is greater than 25.

db.users.find({ age: { $lte: 35 } }, { age: 1, name: 1, _id: 0 })
// Finds users with age less than or equal to 35 and shows only selected fields.
```

### In / Not In / Exists

```javascript
db.users.find({ name: { $in: ["Alice", "Kyle"] } })
// Finds users whose name is in the given list.

db.users.find({ name: { $nin: ["Alice", "Kyle"] } })
// Finds users whose name is not in the given list.

db.users.find({ age: { $exists: true } })
// Finds documents where the age field exists.

db.users.find({ age: { $exists: false } })
// Finds documents where the age field does not exist.
```

### Logical Operators

```javascript
db.users.find({ age: { $gt: 20, $lt: 25 } })
// Finds users whose age is between 20 and 25.

db.users.find({ $and: [{ age: 22 }, { name: "Alice" }] })
// Finds documents that satisfy both conditions.

db.users.find({ $or: [{ age: { $lt: 25 } }, { name: "John" }] })
// Finds documents that satisfy at least one condition.

db.users.find({ age: { $not: { $gte: 25 } } })
// Finds users whose age is less than 25.

db.users.findOne({ age: { $lte: 40 } })
// Returns the first matching document.

db.users.countDocuments({ age: { $lte: 40 } })
// Counts how many documents match the condition.

db.users.find({ "address.street": "22 Main St" })
// Finds users by a value inside a nested object field.
```

## Update Operations

```javascript
// Update age using $set
db.users.updateOne({ _id: ObjectId("YOUR_OBJECT_ID") }, { $set: { age: 41 } })
// Updates one document and changes the age value.

// Increase age using $inc
db.users.updateOne({ _id: ObjectId("YOUR_OBJECT_ID") }, { $inc: { age: 1 } })
// Increases the age by 1.

// Rename a field
db.users.updateOne({ _id: ObjectId("YOUR_OBJECT_ID") }, { $rename: { name: "firstName" } })
// Renames the name field to firstName.

// Update a field again
db.users.updateOne({ _id: ObjectId("YOUR_OBJECT_ID") }, { $set: { age: 32 } })
// Sets a new value for the age field.

// Remove a field
db.users.updateOne({ _id: ObjectId("YOUR_OBJECT_ID") }, { $unset: { age: "" } })
// Deletes the age field from the document.

// Add an item to an array
db.users.updateOne({ _id: ObjectId("YOUR_OBJECT_ID") }, { $push: { hobbies: "Bowling" } })
// Adds a new hobby to the hobbies array.

// Remove an item from an array
db.users.updateOne({ _id: ObjectId("YOUR_OBJECT_ID") }, { $pull: { hobbies: "Bowling" } })
// Removes Bowling from the hobbies array.

// Rename many documents' field
db.users.updateMany({ firstName: { $exists: true } }, { $rename: { firstName: "userName" } })
// Updates all matching documents and renames the field.
```

## Delete Operations

```javascript
db.users.deleteOne({ _id: ObjectId("YOUR_OBJECT_ID") })
// Deletes one matching document.

db.users.deleteMany({ age: { $exists: false } })
// Deletes all documents where the age field is missing.
```

## Topics I Have Not Practiced Yet

### Aggregation

```javascript
db.users.aggregate([
  { $match: { age: { $gte: 25 } } },
  { $group: { _id: "$address.city", total: { $sum: 1 } } },
  { $sort: { total: -1 } }
])
// Filters users, groups them by city, and counts how many are in each city.

// Project only selected fields
db.users.aggregate([
  { $project: { name: 1, age: 1, _id: 0 } }
])
// Chooses which fields to show in the output.
```

### Indexes

```javascript
// Create an index
db.users.createIndex({ email: 1 })
// Creates an index on the email field to make searches faster.

// Create a unique index
db.users.createIndex({ email: 1 }, { unique: true })
// Ensures no two documents have the same email value.

// List indexes
db.users.getIndexes()
// Shows all indexes created for the collection.

// Drop an index
db.users.dropIndex("email_1")
// Removes the index named email_1.
```

### Schema Validation

```javascript
db.createCollection("products", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "price"],
      properties: {
        name: { bsonType: "string" },
        price: { bsonType: ["double", "int"] }
      }
    }
  }
})
// Defines rules so only valid documents can be inserted.
```

### Transactions

```javascript
const session = db.getMongo().startSession()

session.withTransaction(async () => {
  db.users.updateOne({ name: "Alice" }, { $set: { status: "active" } })
  db.orders.insertOne({ user: "Alice", total: 99.99 })
})

session.endSession()
// Runs multiple database operations as one safe unit.
```

### Backup and Restore

```bash
# Dump all databases
mongodump --out ./dump
# Creates a backup of your databases in a folder named dump.

# Restore from dump
mongorestore ./dump
# Restores the backup data back into MongoDB.
```

### Query Performance

```javascript
db.users.find({ age: { $gte: 25 } }).explain("executionStats")
// Shows how MongoDB executes the query so you can study performance.
```

## Quick Notes

- Use `find().pretty()` for readable output.
- Use projection to reduce returned fields.
- Use indexes on frequently queried fields.
- Practice both simple and complex queries regularly.

