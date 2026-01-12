# First Project Java Spring (Task 1)

This project is a web application created as part of the "Spring Framework Apps" course at Vistula University. It demonstrates the basics of Spring Boot, Spring MVC, and Thymeleaf template engine.

## 📋 Requirements & Features
* **Spring Boot Initialization:** Project created using Spring Initializr.
* **MVC Architecture:** Implements the Model-View-Controller design pattern.
* **Thymeleaf Integration:** Renders dynamic HTML content.
* **Static Resources:** Displays images (University Logo) from the static resources folder.
* **Controller Logic:** Handles HTTP GET requests and passes data (parameters) to the view.

## 🚀 How It Works

The application exposes an endpoint that accepts a `name` parameter and renders a greeting page with the Vistula University logo.

### Controller Logic (`HelloController.java`)
The controller maps the `/greeting` endpoint. It accepts an optional parameter `name`. If provided, it displays "Hello, [Name]!", otherwise "Hello, World!".

### Preview
The following screenshot demonstrates the application running on `localhost:8080`, rendering the dynamic text and the static image.

![Screenshot 2026-01-05 012946.png](screenshot/Screenshot%202026-01-05%20012946.png)

## 🛠 Tech Stack
* **Java** (Latest Version)
* **Spring Boot** (Web Starter)
* **Thymeleaf**
* **Lombok**
* **Maven**

## ▶️ How to Run
1.  Clone the repository.
2.  Run the command: `mvn spring-boot:run`
3.  Open browser: `http://localhost:8080/greeting?name=Vistula`