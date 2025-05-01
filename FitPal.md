# Welcome to the FitPal Wiki!
 
This wiki serves as documentation and a guide to understanding how the FitPal fitness app works.

Start by exploring the topics below:

- [Setup Guide](./Setup-Guide)
- [Architecture Overview](./Architecture-Overview)
- [Feature Breakdown](./Features)
- [API Endpoints](./API-Documentation)
- [FAQ](./FAQ)

---

#### Setup Guide

- Clone the repo and install dependencies
- Ensure MongoDB Atlas URI is set in `server.js`
- Run backend and frontend separately
- Use `ng serve` for Angular and `node server.js` for backend

---

#### Architecture Overview

- Angular frontend
- Express.js backend
- MongoDB database (Atlas)
- RESTful API integration
- Authentication stored using LocalStorage

---

#### Features

- Authentication
- Goal setting & editing
- Meal log with macros
- Daily weight tracking
- Graph generation with Chart.js
- Dark Mode + Settings
- Recipe API integration

---

#### API Documentation

| Endpoint             | Method | Description                     |
|----------------------|--------|---------------------------------|
| `/api/signup`        | POST   | Register a new user             |
| `/api/login`         | POST   | Authenticate user login         |
| `/api/meals`         | POST   | Add meal log                    |
| `/api/get-meals`     | POST   | Get today's meals               |
| `/api/log-weight`    | POST   | Log weight                      |
| `/api/get-weight-log`| POST   | Get all logged weights          |
| `/api/save-goals`    | POST   | Save user calorie goals         |
| `/api/goals`         | GET    | Retrieve current goals          |

---

#### ❓ FAQ

- **Can I use this on mobile?**  
Yes, the layout is responsive.

- **Does it support dark mode?**  
Yes, toggle it in Settings.

- **Do I need MongoDB installed locally?**  
Yes and No. It works with MongoDB Atlas (cloud) as in the files, but you could configure it to be locally aswell
