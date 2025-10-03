# Java Hibernate CRUD Demo

This project is a straightforward demonstration of Object-Relational Mapping (ORM) using **Hibernate** with Java. It showcases the basic setup and configuration required to connect a Java application to a **MySQL** database, map a POJO (Plain Old Java Object) to a database table, and persist an object.

The application uses **Maven** to manage dependencies and is developed in the **IntelliJ IDEA** environment.

---

## 🚀 Core Concepts Demonstrated

* **ORM with Hibernate:** Using Hibernate to abstract away JDBC boilerplate and interact with the database using Java objects.
* **Entity Mapping:** Mapping the `Alien` Java class to the `alien_data` table in MySQL using JPA annotations like `@Entity`, `@Table`, `@Id`, and `@Column`.
* **Hibernate Configuration:** Setting up the database connection, dialect, and entity mappings in the `hibernate.cfg.xml` file.
* **Session Management:** Utilizing `SessionFactory` and `Session` to manage the connection and perform database operations.
* **Transaction Management:** Using the `Transaction` API to ensure data integrity by wrapping the database operation (`session.persist()`) within a transaction.

---

## 🛠️ Technology Stack

* **Programming Language:** Java
* **Framework:** Hibernate ORM
* **Database:** MySQL
* **Build Tool:** Apache Maven
* **IDE:** IntelliJ IDEA

---

## ⚙️ How to Run

1.  **Prerequisites:**
    * Java Development Kit (JDK) 8 or higher
    * Apache Maven
    * MySQL Server

2.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    ```

3.  **Database Setup:**
    * Create a database in MySQL (e.g., `hibernate_demo`).
    * Create the table `alien_data` using the following SQL command:
    ```sql
    CREATE TABLE alien_data (
        a_id INT PRIMARY KEY,
        a_name VARCHAR(255),
        tech VARCHAR(255)
    );
    ```

4.  **Configure Hibernate:**
    * Open `src/main/resources/hibernate.cfg.xml`.
    * Update the database URL, username, and password to match your local MySQL setup.

5.  **Build and Run:**
    * Build the project using Maven: `mvn clean install`.
    * Run the `main` method in the `Main.java` class. A new record will be inserted into the `alien_data` table.
