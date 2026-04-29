# 🎬 Movie Database SQL Project

## 📌 Overview

This project demonstrates how to create and analyze a **Movie Database** using SQL.
It includes database creation, table design, data insertion, and analytical queries.

---

## 🛠️ Technologies Used

* SQL (Structured Query Language)
* MySQL / MariaDB

---

## 🗄️ Database Setup

### Create Database

```sql
CREATE DATABASE movie;
USE movie;
```

### Create Table

```sql
CREATE TABLE moviesTable(
    MovieID INT PRIMARY KEY,
    Title VARCHAR(100),
    Genre VARCHAR(60),
    ReleaseYear YEAR,
    Rating DECIMAL(3,1),
    BoxOfficeRevenue BIGINT,
    Director VARCHAR(100)
);
```

---

## 📥 Insert Sample Data

```sql
INSERT INTO moviesTable
(MovieID, Title, Genre, ReleaseYear, Rating, BoxOfficeRevenue, Director)
VALUES
(1, 'Inception', 'Sci-Fi', 2010, 8.8, 830000000, 'Christopher Nolan'),
(2, 'Titanic', 'Romance', 1997, 7.8, 2200000000, 'James Cameron'),
(3, 'The Godfather', 'Crime', 1972, 9.2, 134000000, 'Francis Ford Coppola'),
(4, 'Avatar', 'Sci-Fi', 2009, 7.9, 2840000000, 'James Cameron'),
(5, 'Interstellar', 'Sci-Fi', 2014, 8.6, 677000000, 'Christopher Nolan'),
(6, 'Parasite', 'Thriller', 2019, 8.6, 264000000, 'Bong Joon Ho'),
(7, 'The Dark Knight', 'Action', 2008, 9.0, 1000000000, 'Christopher Nolan'),
(8, 'Schindlers List', 'Drama', 1993, 9.0, 322000000, 'Steven Spielberg'),
(9, 'The Shawshank Redemption', 'Drama', 1994, 9.3, 28300000, 'Frank Darabont'),
(10, 'Pulp Fiction', 'Crime', 1994, 8.9, 213000000, 'Quentin Tarantino');
```

---

## 🔍 SQL Queries (Analysis)

### 1️⃣ Movies Directed by Christopher Nolan

### 2️⃣ Find All Distinct Genres

### 3️⃣ Top 5 Highest-Rated Movies

### 4️⃣ Movies Released Before 2000

### 5️⃣ Total Movies in Each Genre

### 6️⃣ Total Revenue of all movie

### 7️⃣ Movie Rating Between 8.5 to 9

### 8️⃣ A Condition (word 'The') Movie frist word

### 9️⃣ The Highest Revenue Box Office

### 🔟 Movie Released Year After 2000

---

## 📊 Key Insights

* Multiple genres exist such as Sci-Fi, Drama, Crime, and Action
* Christopher Nolan has multiple high-rated movies
* Classic movies (before 2000) still have high ratings
* Drama and Crime genres appear frequently

---

## 🚀 How to Use

1. Run the SQL script in your database tool
2. Execute queries step by step
3. Modify queries for deeper analysis

---

---

## 👨‍💻 Author

**Titas Roy**

---

