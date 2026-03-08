Beauty E-Commerce Website

📌 Overview

Glow Up Beauty is a full-stack beauty e-commerce web application developed to simulate an online makeup and skincare store. The project integrates a structured frontend interface with a Node.js and Express-based backend for handling business logic and data management.

It demonstrates modular backend architecture, RESTful API design, and dynamic frontend interaction.

🛠 Tech Stack

🔹 Frontend

HTML5

CSS3 (Responsive UI & Styling)

Vanilla JavaScript

Dynamic DOM Manipulation

🔹 Backend

Node.js

Express.js

MongoDB

Mongoose

MVC Architecture

Middleware-based request handling

⚙️ Backend Structure

The backend follows a modular architecture:

Models → Database schemas

Controllers → Business logic

Routes → API endpoints

Middleware → Authentication & request validation

Config → Environment configuration

✨ Core Functionalities

Product listing and filtering

Dynamic cart management

Real-time total price calculation

Quantity increment/decrement controls

RESTful API integration

Structured MVC backend setup

Environment-based configuration

📂 Project Structure

glow-up-beauty/

│
├── config/
│   └── db.js   

│
├── controllers/
│   └── productController.js
│   └── authController.js

│
├── middleware/
│   └── authMiddleware.js
│   └── errorMiddleware.js

│
├── models/
│   └── Product.js
│   └── User.js

│
├── routes/
│   └── productRoutes.js
│   └── authRoutes.js

│
├── validators/
│   └── productValidator.js
│   └── authValidator.js

│
├── tests/
│   └── api.test.js

│
├── public/
│   ├── index.html
│   ├── login.html
│   ├── style.css
│   └── script.js

│
├── server.js   

├── package.json

├── package-lock.json

├── .env      

├── .gitignore

└── node_modules/
