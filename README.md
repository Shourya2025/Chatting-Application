# Real-Time Chat Application

A real-time chat application built using **Spring Boot** and **WebSocket**, enabling instant communication between multiple users with a sleek and responsive user interface.

## Learning Journey
This project was developed as part of my Spring Boot learning journey.  
---

## Features
- Real-time messaging with WebSocket and STOMP protocol  
- Clean, modern, and responsive UI  
- Supports multiple concurrent users  
- Simple and intuitive chat experience  
- Built with Bootstrap for modern design aesthetics  
- Fully mobile-responsive layout

---

## Tech Stack

### Backend
- Spring Boot 3.4.5  
- Spring WebSocket  
- Java 21  
- Maven  

### Frontend
- HTML5  
- CSS3  
- JavaScript  
- Bootstrap 5.3.6  
- SockJS  
- STOMP.js  

---

## Prerequisites
Make sure the following are installed on your system:
- Java **21** or higher  
- Maven **3.9.9** or higher  
- A modern web browser (Chrome, Edge, Firefox, Safari)  

---

## Getting Started

### Installation

Clone the repository:



Build the project:


Run the application:


After successful startup, the app will be available at:


---

## Usage

1. Open your browser and go to  
   `http://localhost:8080/chat`  
2. Enter your display name in the **"Your name"** field  
3. Start chatting in real time — messages will appear instantly to all connected users  

---

## Project Structure


---

## Usage

1. Open your browser and go to  
   `http://localhost:8080/chat`  
2. Enter your display name in the **"Your name"** field  
3. Start chatting in real time — messages will appear instantly to all connected users  

---

## Project Structure


---

## Usage

1. Open your browser and go to  
   `http://localhost:8080/chat`  
2. Enter your display name in the **"Your name"** field  
3. Start chatting in real time — messages will appear instantly to all connected users  

---

## Project Structure

src/
├── main/
│ ├── java/
│ │ └── com/
│ │ └── chat/
│ │ └── app/
│ │ ├── config/
│ │ │ └── WebSocketConfig.java
│ │ ├── controller/
│ │ │ └── ChatController.java
│ │ ├── model/
│ │ │ └── ChatMessage.java
│ │ └── AppApplication.java
│ └── resources/
│ ├── templates/
│ │ └── chat.html
│ └── application.properties

text
---

## WebSocket Configuration

The app uses **STOMP** (Simple Text Oriented Messaging Protocol) over WebSocket for message handling.

- **WebSocket Endpoint:** `/chat`  
- **Message Broker Prefix:** `/topic`  
- **Application Destination Prefix:** `/app`  

---

## Author
Developed by *[Your Name]* — passionate about building scalable real-time applications with Java and Spring Boot.

---

## License
This project is open source and available under the [MIT License](LICENSE).  
