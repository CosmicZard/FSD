# FSD Workshop-I (25VA351) — B.Tech III Semester

Complete repository containing all **10 Syllabus Experiments**, **5 Assignments**, and a **Full-Stack Mini Project** (**CampusFlow Student Management System**).

- **Student:** Roshani Singh
- **Course:** B.Tech III Semester — FSD Workshop-I (`25VA351`)
- **Repository:** https://github.com/roshani0987/FSDSemester-3Workshop.git

---

## 📁 Folder Structure

```text
FSDSemester-3Workshop/
├── Experiments/
│   ├── Exp-01-EventEmitter-EventLoop/
│   ├── Exp-02-FS-CRUD/
│   ├── Exp-03-Basic-HTTP-Server/
│   ├── Exp-04-Basic-GraphQL-API/
│   ├── Exp-05-Node-HTTP-Routes/
│   ├── Exp-06-Express-HTML-Server/
│   ├── Exp-07-MongoDB-Setup/
│   ├── Exp-08-MongoDB-CRUD/
│   ├── Exp-09-Express-MongoDB-REST-API/
│   └── Exp-10-GitHub-Deployment/
├── Assignments/
│   ├── Assignment-01-Product-Management-API/
│   ├── Assignment-02-Library-Management-System/
│   ├── Assignment-03-Static-Custom-Header-Server/
│   ├── Assignment-04-Railway-GraphQL-API/
│   └── Assignment-05-Student-Records-MongoDB-API/
├── Mini-Project-Student-Management-System/
├── .gitignore
└── README.md
```

---

## 🧪 10 Syllabus Experiments

| Exp | Title | Tech Stack | Run Command |
|-----|-------|------------|-------------|
| 1 | [Custom EventEmitter, DOM-like Events & Event Loop](./Experiments/Exp-01-EventEmitter-EventLoop) | Node.js `events`, `fs` | `node 01_custom_event_emitter.js` |
| 2 | [File CRUD Operations using `fs` Module](./Experiments/Exp-02-FS-CRUD) | Node.js `fs.promises` | `node fs_crud.js` |
| 3 | [Basic HTTP Server (`Hello World`, headers, status)](./Experiments/Exp-03-Basic-HTTP-Server) | Node.js `http` | `node server.js` |
| 4 | [Basic GraphQL API (`express-graphql`)](./Experiments/Exp-04-Basic-GraphQL-API) | Express, GraphQL | `npm install && npm start` |
| 5 | [GET, POST, PUT, DELETE Routes in Node.js](./Experiments/Exp-05-Node-HTTP-Routes) | Node.js `http` | `node server.js` |
| 6 | [Express.js Server Serving HTML via `fs`](./Experiments/Exp-06-Express-HTML-Server) | Express, `fs`, HTML | `npm install && npm start` |
| 7 | [MongoDB Setup (`studentDB.students`)](./Experiments/Exp-07-MongoDB-Setup) | MongoDB / Atlas, Mongoose | `mongosh setup_studentDB.js` |
| 8 | [MongoDB CRUD Operations](./Experiments/Exp-08-MongoDB-CRUD) | MongoDB / Atlas, Mongoose | `mongosh crud_queries.js` |
| 9 | [Express + MongoDB Student REST API](./Experiments/Exp-09-Express-MongoDB-REST-API) | Express, Mongoose | `npm install && npm start` |
| 10 | [Push MongoDB + Express Project to GitHub](./Experiments/Exp-10-GitHub-Deployment) | Git, GitHub | See folder README |

---

## 📝 5 Assignments

| # | Assignment | Tech Stack | Highlights |
|---|------------|------------|------------|
| 1 | [Product Management REST API](./Assignments/Assignment-01-Product-Management-API) | Node.js, Express | Full CRUD + `/products/category/:category` filter |
| 2 | [Library Management System](./Assignments/Assignment-02-Library-Management-System) | HTML, CSS, JS, Express | Full web UI CRUD, search, status filter, stats |
| 3 | [Static File & Custom Header Server](./Assignments/Assignment-03-Static-Custom-Header-Server) | Node.js `http` | Text `/`, HTML `/about`, JSON `/info`, `404` handler |
| 4 | [Railway Ticket Booking GraphQL API](./Assignments/Assignment-04-Railway-GraphQL-API) | Express, `express-graphql` | Nested `Train`/`Passenger`/`Booking`, `SeatClass` enum, seat validation |
| 5 | [Student Records REST API with MongoDB](./Assignments/Assignment-05-Student-Records-MongoDB-API) | Express, Mongoose | MVC structure, `?minAge=`, ObjectId & duplicate email validation |

---

## 🚀 Full-Stack Mini Project

### [CampusFlow — Student Management System](./Mini-Project-Student-Management-System)
A full-stack Student Management System inspired by Value-Added Experiments 11 & 12:
- **Backend:** Node.js + Express REST API + Mongoose schema
- **Smart Dual Persistence:** Works with **MongoDB** when `MONGO_URI` is set, and automatically falls back to **local JSON file storage** when MongoDB isn't running — zero setup friction!
- **Frontend:** Responsive dashboard with KPI cards, live search/filters, Add/Edit & Delete modals, CSV export, and Dark/Light theme toggle
- **Docker Ready:** Includes `Dockerfile` and `docker-compose.yml`

```bash
cd Mini-Project-Student-Management-System
npm install
npm start
# Open http://localhost:5050
```

---

## 📌 Notes on Environment Variables
- Never commit `.env` files or `node_modules/`.
- For MongoDB projects (`Exp-07`, `Exp-08`, `Exp-09`, `Assignment-05`), copy `.env.example` to `.env` and enter your local MongoDB or MongoDB Atlas connection string.
