# Online Admission Portal

A desktop application built with **JavaFX** that helps students explore universities, apply for admission, chat with supporters, and track their applications — all backed by a MySQL database.

## Features

- 🏫 Browse universities and program details
- 📝 Apply for admission online
- 💬 Real-time chat between students and supporters
- 👤 Student profile management
- 🔍 Search universities/courses
- 🎯 Career guidance section
- ⭐ Wishlist for saving universities

## Tech Stack

- **Language:** Java
- **UI:** JavaFX (FXML)
- **Database:** MySQL
- **Libraries:** ControlsFX, BootstrapFX, MySQL 

## Getting Started

### Prerequisites
- JDK 17+
- Maven (or use the included `mvnw` / `mvnw.cmd`)
- XAMPP / MySQL Server

### 1. Set up the database
1. Start MySQL (via XAMPP or standalone).
2. Create a database named **`javaproject`**.
3. Create the required tables: `students`, `supporters`, `universities`, `apply_now`, `chat`, `wish_list`.

### 2. Configure the connection
Open `src/main/java/org/example/demo1/chat/databaseConnection.java` and update if needed:
```java
private static final String url = "jdbc:mysql://localhost:3308/javaproject";
private static final String username = "root";
private static final String password = "";
```
> Note the port is `3308` — change it to `3306` if your MySQL runs on the default port.

### 3. Build and run
```bash
./mvnw clean install
./mvnw javafx:run
```
Or open the project in **IntelliJ IDEA / VS Code** and run `HelloApplication.java`.

## Project Structure

```
practice1/
├── src/main/java/org/example/demo1/
│   ├── chat/              # Chat feature + DB connection
│   ├── HelloApplication.java   # Entry point
│   └── ...                # UI controllers (Profile, Search, Career, etc.)
├── src/main/resources/    # FXML views
└── pom.xml
```

## License

This project is for educational purposes.
