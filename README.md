# 🦀 Rust-SQLITE

A beginner-friendly yet production-oriented example demonstrating how to use **Rust** with **SQLite** using the powerful **SQLx** crate. This project shows how to create a SQLite database, initialize its schema, connect asynchronously, and perform CRUD-ready database operations without requiring a separate database server.

---

## 📖 Overview

Rust-SQLITE is a simple database project built to demonstrate asynchronous database programming in Rust.

The project automatically:

- Creates a SQLite database if it doesn't already exist.
- Creates required tables.
- Enables SQLite foreign key support.
- Connects using SQLx's asynchronous connection pool.
- Inserts records into the database.
- Returns execution results.
- Uses Async-Std runtime for asynchronous execution.

This project is an excellent starting point for developers wanting to build:

- CLI applications
- Desktop applications
- Backend APIs
- Inventory systems
- Todo applications
- Local data storage
- Embedded database applications

---

# ✨ Features

- ✅ SQLite database creation
- ✅ Automatic schema creation
- ✅ SQLx async connection pooling
- ✅ Foreign key support
- ✅ Async database operations
- ✅ Clean project structure
- ✅ Rust ownership safety
- ✅ Error handling using `Result`
- ✅ Easy to extend

---

# 🛠 Technologies Used

| Technology | Purpose |
|------------|---------|
| Rust | Programming Language |
| SQLx | Async SQL Toolkit |
| SQLite | Embedded Database |
| Async-Std | Async Runtime |
| Futures | Async utilities |

---

# 📂 Project Structure

```
Rust-SQLITE
│
├── src
│   └── main.rs
│
├── Cargo.toml
│
├── sqlite.db
│
└── README.md
```

---

# 📦 Dependencies

```toml
[dependencies]
sqlx = { version = "0.5.9", features = [
    "runtime-async-std-native-tls",
    "sqlite"
] }

async-std = { version = "1.6", features = ["attributes"] }

futures = "0.3.18"
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/Hellboy28D/Rust-SQLITE.git
```

Move into the project

```bash
cd Rust-SQLITE
```

Build the project

```bash
cargo build
```

Run

```bash
cargo run
```

---

# ⚙️ How It Works

When the application starts:

1. Checks whether the SQLite database exists.
2. Creates one if it doesn't.
3. Connects using SQLx Pool.
4. Enables foreign key constraints.
5. Creates required tables.
6. Inserts a sample row.
7. Prints the query result.

Everything happens asynchronously.

---

# 🗃 Database Schema

## Settings Table

| Column | Type | Description |
|---------|------|-------------|
| settings_id | INTEGER | Primary Key |
| description | TEXT | Description |
| created_on | DATETIME | Creation timestamp |
| updated_on | DATETIME | Last update |
| done | BOOLEAN | Completion flag |

---

## Project Table

| Column | Type |
|---------|------|
| project_id | INTEGER |
| product_name | TEXT |
| created_on | DATETIME |
| updated_on | DATETIME |
| img_directory | TEXT |
| out_directory | TEXT |
| status | TEXT |
| settings_id | INTEGER |

Foreign Key

```
settings_id
      ↓
settings.settings_id
```

---

# 🦀 SQLx Example

Connecting to database

```rust
let pool = SqlitePool::connect(&db_url).await?;
```

Running Query

```rust
sqlx::query(query)
    .execute(&pool)
    .await?;
```

Insert Data

```rust
sqlx::query(
    "INSERT INTO settings(description)
     VALUES($1)"
)
.bind("testing")
.execute(&pool)
.await?;
```

---

# 📸 Example Output

```
Database created Successfully

SqliteQueryResult {
    changes: 1,
    last_insert_rowid: 1
}
```

---

# 🔄 Workflow

```
Application Starts
        │
        ▼
Check Database Exists
        │
        ▼
Create Database
        │
        ▼
Create Tables
        │
        ▼
Connect Pool
        │
        ▼
Execute SQL
        │
        ▼
Insert Data
        │
        ▼
Display Result
```

---

# 🎯 Learning Objectives

This project teaches:

- Rust async programming
- SQLx basics
- SQLite integration
- Connection pooling
- Schema creation
- Parameter binding
- Error handling
- Async functions
- Rust ownership with databases

---

# 🔮 Future Improvements

Some possible future enhancements include:

- CRUD Operations
- Update Queries
- Delete Queries
- Search Queries
- Transactions
- Logging
- Unit Tests
- SQLx Macros
- Diesel ORM Comparison
- Configuration File Support
- CLI Interface
- REST API using Axum
- Authentication
- Database Migrations
- Pagination
- Repository Pattern
- Generic Database Layer

---

# 📚 Useful Commands

Run

```bash
cargo run
```

Build

```bash
cargo build
```

Release Build

```bash
cargo build --release
```

Format Code

```bash
cargo fmt
```

Lint

```bash
cargo clippy
```

Test

```bash
cargo test
```

Clean

```bash
cargo clean
```

---

# 📖 Learning Resources

- Rust Book
- SQLx Documentation
- SQLite Documentation
- Async-Std Documentation

---

# 🤝 Contributing

Contributions are welcome!

If you'd like to improve this project:

1. Fork the repository.
2. Create your feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

# ⭐ Why SQLx?

SQLx is one of the fastest and safest database libraries available for Rust.

Advantages include:

- Compile-time checked queries
- Async support
- Multiple database support
- Lightweight
- High performance
- No ORM overhead
- Strong type safety

---

# 📄 License

This project is open-source and available under the **MIT License**.

---

# 👨‍💻 Author

**Hellboy28D**

GitHub: https://github.com/Hellboy28D

---

If you found this project helpful, consider giving it a ⭐ on GitHub!
