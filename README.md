# 📦 Inventory Management System using Java Servlets & MySQL

A web-based **Inventory Management System** developed using **Java Servlets, JSP, JDBC, MySQL, and Apache Tomcat**.  
This project allows users to **add, view, update, delete, and search products** through a browser-based interface.

---

## 🚀 Features

- Add new products to inventory  
- View all products in a table  
- Edit existing product details  
- Delete products with confirmation  
- Search products by name  
- Real-time database interaction using JDBC  
- Clean MVC-style architecture  
- Simple and scalable design  

---

## 🛠️ Technologies Used

- **Backend:** Java Servlets, JDBC  
- **Frontend:** JSP, HTML, CSS (Bootstrap-ready)  
- **Database:** MySQL  
- **Web Server:** Apache Tomcat 9  
- **IDE:** Eclipse / VS Code  
- **JDK:** Java 11+  

---

## 🧱 Project Architecture
InventorySystem
│
├── src/main/java
│ └── com.inventory.web
│ ├── DB.java
│ ├── Product.java
│ ├── ProductDAO.java
│ ├── ProductListServlet.java
│ ├── AddProductServlet.java
│ ├── EditProductServlet.java
│ ├── UpdateProductServlet.java
│ └── DeleteProductServlet.java
│
├── src/main/webapp
│ ├── index.jsp
│ ├── add_product.jsp
│ ├── edit_product.jsp
│ └── WEB-INF
│ └── lib
│ └── mysql-connector-j-9.5.0.jar
│
└── README.md

---

## 🗄️ Database Schema

### Products Table

sql
CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(150) NOT NULL,
    description TEXT,
    price DECIMAL(10,2),
    quantity INT
);


⚙️ Setup & Installation
1️⃣ Prerequisites

Java JDK 11 or above

Apache Tomcat 9+

MySQL Server

Eclipse IDE or VS Code

2️⃣ Database Setup
CREATE DATABASE inventorydb;
USE inventorydb;


Create the products table using the schema above.
3️⃣ Configure Database Connection

Edit DB.java:

String url = "jdbc:mysql://localhost:3306/inventorydb";
String user = "your_mysql_username";
String password = "your_mysql_password";


4️⃣ Run the Project

Import the project into Eclipse

Add the project to Tomcat Server

Start Tomcat

Open browser:

http://localhost:2552/InventorySystem/products
