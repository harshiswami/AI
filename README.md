 CREATE TABLE recipes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    cuisine VARCHAR(100),
    rating FLOAT,
    total_time VARCHAR(50),
    serves VARCHAR(50),
    description TEXT,
    calories VARCHAR(20),
    carbohydrateContent VARCHAR(20),
    cholesterolContent VARCHAR(20),
    fiberContent VARCHAR(20),
    proteinContent VARCHAR(20),
    saturatedFatContent VARCHAR(20),
    sodiumContent VARCHAR(20),
    sugarContent VARCHAR(20),
    fatContent VARCHAR(20)
)const express = require("express");
const mysql = require("mysql2");
const bodyParser = require("body-parser");
const app = express();
app.use(bodyParser.json());

// DB Connection
const db = mysql.createConnection({
    host: "localhost",
    user: "root",
    password: "yourpassword",
    database: "recipesdb"
});
db.connect(err => {
    if (err) throw err;
    console.log("DB Connected!");
});

// Get all recipes
app.get("/recipes", (req, res) => {
    db.query("SELECT * FROM recipes", (err, results) => {
        if (err) throw err;
        res.json(results);
    });
});

// Search API (filter by title/cuisine)
app.get("/search", (req, res) => {
    const { q } = req.query;
    db.query(
        "SELECT * FROM recipes WHERE title LIKE ? OR cuisine LIKE ?",
        [%${q}%, %${q}%],
        (err, results) => {
            if (err) throw err;
            res.json(results);
        }
    );
});

// Get single recipe
app.get("/recipes/:id", (req, res) => {
    db.query(
        "SELECT * FROM recipes WHERE id=?",
        [req.params.id],
        (err, results) => {
            if (err) throw err;
            res.json(results[0]);
        }
    );
});

// Start server
app.listen(3000, () => console.log("Server running on port 3000"));
 import React, { useState, useEffect } from "react";

function App() {
  const [recipes, setRecipes] = useState([]);
  const [search, setSearch] = useState("");

  useEffect(() => {
    fetch("http://localhost:3000/recipes")
      .then(res => res.json())
      .then(data => setRecipes(data));
  }, []);

  const handleSearch = () => {
    fetch(http://localhost:3000/search?q=${search})
      .then(res => res.json())
      .then(data => setRecipes(data));
  };

  return (
    <div className="p-5">
      <h1>Recipe List</h1>
      <input 
        type="text"
        placeholder="Search..."
        value={search}
        onChange={e => setSearch(e.target.value)}
      />
      <button onClick={handleSearch}>Search</button>

      <table border="1" style={{ width: "100%", marginTop: "20px" }}>
        <thead>
          <tr>
            <th>Title</th>
            <th>Cuisine</th>
            <th>Rating</th>
            <th>Total Time</th>
            <th>Serves</th>
          </tr>
        </thead>
        <tbody>
          {recipes.map(r => (
            <tr key={r.id}>
              <td>{r.title}</td>
              <td>{r.cuisine}</td>
              <td>{r.rating} ⭐</td>
              <td>{r.total_time}</td>
              <td>{r.serves}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
export default App;
