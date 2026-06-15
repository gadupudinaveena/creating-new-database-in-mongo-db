Prerequisites

Make sure you have the following installed:

Node.js
npm
MongoDB (local) OR a cloud database like MongoDB Atlas
 1. Create MongoDB Database
Option A: Local MongoDB

Start MongoDB server:

mongod

Open Mongo shell:

mongosh

Create a database:

use mernDB

Create a collection:

db.createCollection("users")
Option B: MongoDB Atlas (Recommended)
Go to MongoDB Atlas
Create a cluster
Create a database user & password
Whitelist your IP address

Get connection string like:

mongodb+srv://<username>:<password>@cluster0.mongodb.net/mernDB
 2. Environment Variables

Create a .env file in the backend folder:

MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/mernDB
PORT=5000
3. Connect Database (Backend)

Install dependencies:

npm install mongoose dotenv




Create config/db.js:

const mongoose = require("mongoose");

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    console.log("MongoDB Connected");
  } catch (error) {
    console.error(error);
    process.exit(1);
  }
};

module.exports = connectDB;

Use Database in Server

In server.js:
const express = require("express");
const dotenv = require("dotenv");
const connectDB = require("./config/db");

dotenv.config();
connectDB();

const app = express();

app.use(express.json());

app.listen(process.env.PORT, () =>
  console.log(`Server running on port ${process.env.PORT}`)
);


Create a Model (Example)

Create models/User.js:
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
  name: String,
  email: String,
  password: String,
}, { timestamps: true });

module.exports = mongoose.model("User", userSchema);


6. Perform CRUD Operations
Create User
const User = require("./models/User");

const newUser = await User.create({
  name: "John",
  email: "john@example.com",
  password: "123456"
});
Read Users
const users = await User.find();
Update User
await User.findByIdAndUpdate(id, { name: "Updated Name" });
Delete User
await User.findByIdAndDelete(id);
 7. Testing API

 test APIs using:

Postman
Thunder Client (VS Code extension)
