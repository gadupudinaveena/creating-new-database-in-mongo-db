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
