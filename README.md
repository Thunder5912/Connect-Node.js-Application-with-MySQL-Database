# Node.js + MySQL Integration 🚀

This project demonstrates how to connect a Node.js application with a MySQL database and perform basic CRUD (Create, Read, Update, Delete) operations.

---

## 📌 Features

- Connect Node.js to MySQL
- Perform CRUD operations
- Use environment variables for security
- Simple and beginner-friendly structure

---

## 🛠️ Tech Stack

- Node.js
- MySQL
- Express.js
- mysql2 (or mysql)

---

## 📂 Project Structure

node-mysql-app/ │── config/ │   └── db.js │── routes/ │   └── userRoutes.js │── controllers/ │   └── userController.js │── models/ │   └── userModel.js │── .env │── app.js │── package.json

---

## ⚙️ Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/node-mysql-app.git
cd node-mysql-app

2. Install dependencies:



npm install


---

🔑 Environment Variables

Create a .env file in the root directory:

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=yourpassword
DB_NAME=testdb
PORT=3000


---

🗄️ MySQL Setup

1. Open MySQL and create a database:



CREATE DATABASE testdb;

2. Create a sample table:



USE testdb;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);


---

🔌 Database Connection

Create config/db.js:

const mysql = require('mysql2');
require('dotenv').config();

const db = mysql.createConnection({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME
});

db.connect((err) => {
  if (err) {
    console.error('Database connection failed:', err);
    return;
  }
  console.log('Connected to MySQL');
});

module.exports = db;


---

🚀 Server Setup

Create app.js:

const express = require('express');
const db = require('./config/db');
require('dotenv').config();

const app = express();
app.use(express.json());

app.get('/', (req, res) => {
  res.send('Node.js MySQL Connected');
});

app.listen(process.env.PORT, () => {
  console.log(`Server running on port ${process.env.PORT}`);
});


---

📌 CRUD Example

Create User

app.post('/users', (req, res) => {
  const { name, email } = req.body;
  db.query(
    'INSERT INTO users (name, email) VALUES (?, ?)',
    [name, email],
    (err, result) => {
      if (err) return res.status(500).send(err);
      res.send('User added successfully');
    }
  );
});


---

Read Users

app.get('/users', (req, res) => {
  db.query('SELECT * FROM users', (err, results) => {
    if (err) return res.status(500).send(err);
    res.json(results);
  });
});


---

Update User

app.put('/users/:id', (req, res) => {
  const { name, email } = req.body;
  const { id } = req.params;

  db.query(
    'UPDATE users SET name = ?, email = ? WHERE id = ?',
    [name, email, id],
    (err, result) => {
      if (err) return res.status(500).send(err);
      res.send('User updated successfully');
    }
  );
});


---

Delete User

app.delete('/users/:id', (req, res) => {
  const { id } = req.params;

  db.query('DELETE FROM users WHERE id = ?', [id], (err, result) => {
    if (err) return res.status(500).send(err);
    res.send('User deleted successfully');
  });
});


---

▶️ Run the Application

node app.js


---

🧪 API Testing

Use tools like:

Postman

Thunder Client

cURL



---

📌 Notes

Always use .env for sensitive data

Use prepared statements (?) to prevent SQL injection

Prefer mysql2 for better performance and promise support



---

🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.


---

📄 License

This project is licensed under the MIT License.
