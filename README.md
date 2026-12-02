# Java App Migration: Part 4 - Hibernate APP

> Author: Mahdi Aouchiche (<https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP>)

## Overview

This Java App Migration Part 4:

Showcases the migration of the Employee Management System from raw SQL and JDBC to **Hibernate**, which uses an Object-Relational Mapping (ORM) approach.

The Java Web Application manages employees and departments across a company using a layered **MVCS (Model-View-Controller-Service)** architecture backed by **Hibernate ORM, HQL, Second-Level Caching, and MySQL**.

> Note: Login info to run the app: `username = Admin`, `password = 123`

---

### Architectural Overview: Migrating from Raw JDBC to Hibernate ORM

In Part 3, database operations relied on manual SQL strings, `PreparedStatement` parameters, and `ResultSet` parsing. Part 4 replaces boilerplate JDBC code with object-oriented persistence, HQL queries, and built-in caching:

| Feature | Old Architecture (Part 3: Raw JDBC) | New Architecture (Part 4: Hibernate ORM) |
|:---|:---|:---|
| **Data Persistence** | Manual SQL queries executed through `Connection` and `PreparedStatement`. | Object-Relational Mapping (ORM) via Hibernate `SessionFactory` and `Session`. |
| **Query Language** | Database-specific raw SQL strings (`SELECT`, `INSERT`, `UPDATE`, `DELETE`). | Database-independent **Hibernate Query Language (HQL)** and Criteria API. |
| **Entity Relationships** | Many-to-many join tables managed manually in SQL queries. | Declarative `@ManyToMany` mapping between `Employee` (owning side) and `Department` (inverse side). |
| **Performance & Caching** | Every read operation hits the MySQL database directly. | Built-in **First-Level (Session)** and **Second-Level (SessionFactory)** caching to minimize database round trips. |
| **Application Layers** | Servlets calling JDBC DAO classes directly. | Decoupled **MVCS Architecture** (Servlets, Service Layer, Hibernate DAO Layer, JSP Views). |

---

### Major Advantages

* **Object-Oriented Database Interaction**: Hibernate allows developers to interact with the database using Java objects instead of writing raw SQL queries. This aligns with object-oriented programming principles, making code more intuitive and easier to manage by abstracting away database-specific SQL dialects. Developers write queries in Hibernate Query Language (HQL) or use the Criteria API, and Hibernate translates these into the appropriate SQL for the underlying database. This makes applications more portable and easier to migrate between different database systems without extensive code changes.
* **Built-In Caching Mechanisms**: Hibernate incorporates built-in caching mechanisms (first-level and second-level caches) that can significantly improve application performance by reducing the number of database round trips. JDBC does not offer such caching out of the box, requiring developers to implement custom caching solutions.

---

### App Implementation

* **Build & Dependency Management**: Apache Maven build project using `pom.xml` for configuration and dependencies.
* **Bidirectional Entity Mapping**: Showcases a `@ManyToMany` relationship between the `Employee` Entity (the owning side) and the `Department` Entity (the inverse side).
* **Complete CRUD Operations**: Implements all CRUD operations (Create, Read, Update, Delete) to demonstrate how Hibernate significantly reduces code boilerplate compared to raw JDBC by abstracting away low-level database interaction details.
* **SQL & Cache Logging**: Enabled specific logging configurations in the Hibernate configuration to observe generated SQL queries in the console when accessing the database versus when data is retrieved directly from the cache.
* **Layered MVCS Architecture**:
  * **Controller layer**: Servlets to handle HTTP requests and responses.
  * **Service layer**: Business logic and validation.
  * **Model layer**: Hibernate ORM entities, DAOs, and MySQL database.
  * **View layer**: JSP, HTML, and CSS.

---

### Setup & Running Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP.git
   ```

2. **Configure MySQL Database:**
   Ensure MySQL is running locally on port `3306` and update your database credentials (`hibernate.connection.username` and `hibernate.connection.password`) in `hibernate.cfg.xml` if needed. Hibernate will automatically generate or update the required tables and join tables.

3. **Deploy and Run on Apache Tomcat:**
   Import the project into Eclipse or IntelliJ as a Maven Web Project, deploy it onto an **Apache Tomcat** server, and open:
   ```text
   http://localhost:8080/Java-App-Migration-4_HIBERNATE-APP/
   ```
   Sign in using `username = Admin` and `password = 123`.

---

### Migration Series Roadmap
* **Part 1:** [JDBC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP) (Console / JDBC)
* **Part 2:** [Servlet APP](https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP) (Java Servlets)
* **Part 3:** [JSP APP](https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP) (JavaServer Pages)
* **Part 4:** [Hibernate APP](https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP) (Hibernate ORM)
* **Part 5:** [Spring XML Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP) (Spring IoC XML)
* **Part 6:** [Spring Annotation Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-6_Spring-Annotation-Configuration-APP) (Spring Annotations)
* **Part 7:** [Spring MVC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-7_Spring-MVC-APP) (Spring MVC)
* **Part 8:** [Spring Boot Security with OAuth 2.0 APP](https://github.com/mahdi-aouchiche/Java-App-Migration-8_Spring-Boot-Security-with-OAuth-2.0) (Spring Boot 3 / OAuth 2.0)

---

### Java App Migration Series (Complete Roadmap)

Follow the step-by-step evolution of this Employee Management System from a standalone console application to a modern, OAuth 2.0-secured Spring Boot application:

| Part | Repository | Core Architecture & Tech Stack |
|:---|:---|:---|
| **Part 1** | [JDBC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP) | Console application using Core Java, raw JDBC, SQL, and MySQL. |
| **Part 2** | [Servlet APP](https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP) | Web application introducing a browser UI with Java Servlets and JDBC. |
| **Part 3** | [JSP APP](https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP) | Separating presentation views from Servlet controllers using JavaServer Pages (JSP). |
| **Part 4** | **[Hibernate APP](https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP)** | **Replacing raw SQL with Hibernate ORM, HQL, many-to-many mapping, and 2nd-level caching.** |
| **Part 5** | [Spring XML Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP) | Introducing Spring IoC and Dependency Injection via XML configuration (`applicationContext.xml`). |
| **Part 6** | [Spring Annotation Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-6_Spring-Annotation-Configuration-APP) | Migrating Spring IoC from XML to Java annotations (`@Configuration`, `@Bean`, `@Service`, `@Repository`). |
| **Part 7** | [Spring MVC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-7_Spring-MVC-APP) | Refactoring Servlets into `@Controller` classes with `DispatcherServlet`, JSTL, and Expression Language (EL). |
| **Part 8** | [Spring Boot Security with OAuth 2.0 APP](https://github.com/mahdi-aouchiche/Java-App-Migration-8_Spring-Boot-Security-with-OAuth-2.0) | Migrating to Spring Boot 3 with embedded Tomcat, JPA `EntityManager`, and Spring Security OAuth 2.0 (GitHub, Facebook, Google). |
