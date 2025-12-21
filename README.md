# Mini Message Board
A full server side message board web application built with Node.js, Express, and PostgreSQL, developed as part of The Odin Project backend curriculum and enhanced with real database persistence and cloud deployment. This app lets users post messages that are stored in a database and rendered dynamically. 

## 🚀 What It Does
- Users can view a list of messages on the homepage
- Users can submit new messages through a form
- Messages (with text, author, and timestamp) are persisted in a PostgreSQL database using raw SQL queries
- The app serves dynamic pages using Express routes and EJS templates
- Deployed to a PaaS platform so the app is publicly accessible in production

## 🎨 Live preview ( Non-reponsive)
The server will take a few second to start as it'is deployed on free plan (Le serveur prendra un peu de temps pour demarer car l'app est deploye sur un plan gratuit de Render).
[See the apllication (Voir l'application)](https://mini-message-board-t92g.onrender.com/)

## ✨ Key Technologies & Concepts
- Node.js — JavaScript runtime for the backend
- Express — routing and server framework
- PostgreSQL — relational database for storing messages
- Raw SQL queries by pg library — direct queries for create/read operations
- EJS — server-side template rendering
- PaaS deployment — live hosting (Render)
- Middleware for parsing form data and handling routes 

## 📁 Project Structure
```

├── README.md
├── app.js
├── controllers
│   ├── indexController.js
│   ├── messageController.js
│   └── newMessageController.js
├── db
│   ├── pool.js
│   ├── populateDb.js
│   └── queries.js
├── errors
│   └── NotFoundError.js
├── eslint.config.js
├── package-lock.json
├── package.json
├── public
│   ├── 404.css
│   └── styles.css
├── routes
│   └── router.js
└── views
    ├── pages/
    └── partials/
```
## 🧠 What I Learned
- How to install and configure an Express server
- How to structure backend routes (GET, POST) for pages and actions
- How to connect to PostgreSQL and execute raw SQL queries for CRUD
- How to render dynamic content with EJS templates
- How to persist data between server restarts
- How to deploy a full Node/Express app to a PaaS provider for public access
- This project was my first experience using a real database and deploying a dynamic application to the web.

## 🏁 Summary
This Mini Message Board project combines core backend skills — routing, databases, server-side rendering, persistence, and deployment — into a functional web application with real-world relevance. It demonstrates my ability to build and deploy a full server-side feature with database integration, a key skill for junior full-stack and backend roles.
