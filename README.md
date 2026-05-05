# 📝 Fullstack Notes App

A modern **full-stack Notes Application** built using **Next.js (App Router)** and **MongoDB**, supporting complete CRUD operations with a clean and responsive UI.

---

## 🚀 Features

- ✨ Create new notes
- 📄 View all notes
- ✏️ Edit existing notes
- 🗑️ Delete notes
- ⚡ Instant UI updates (client-side state)
- 📡 RESTful API with Next.js route handlers
- 🎯 Clean and minimal UI design

---

## 🛠️ Tech Stack

| Category   | Technology                         |
| ---------- | ---------------------------------- |
| Frontend   | Next.js (App Router), React        |
| Backend    | Next.js API Routes                 |
| Database   | MongoDB + Mongoose                 |
| Styling    | CSS (Custom + Google Fonts)        |
| Deployment | (Optional: Vercel / Render / etc.) |

---

## 📁 Project Structure

```
notes-app/
│
├── app/
│   ├── api/notes/        # API routes (GET, POST, PUT, DELETE)
│   ├── notes/new/        # Create note page
│   └── page.js           # Home page
│
├── components/
│   ├── NotesList.jsx     # Display notes
│   ├── NotesClient.jsx   # Create note form
│   ├── header/
│   └── footer/
│
├── lib/
│   └── db.js             # MongoDB connection
│
├── models/
│   └── Note.js           # Mongoose schema
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/shivkantx/fullstack-notes-app.git
cd fullstack-notes-app
```

---

### 2️⃣ Install dependencies

```bash
npm install
```

---

### 3️⃣ Setup environment variables

Create a `.env.local` file:

```env
MONGODB_URI=your_mongodb_connection_string
```

---

### 4️⃣ Run the development server

```bash
npm run dev
```

---

### 5️⃣ Open in browser

```
http://localhost:3000
```

---

## 🔗 API Endpoints

| Method | Endpoint       | Description     |
| ------ | -------------- | --------------- |
| GET    | /api/notes     | Get all notes   |
| POST   | /api/notes     | Create new note |
| GET    | /api/notes/:id | Get single note |
| PUT    | /api/notes/:id | Update note     |
| DELETE | /api/notes/:id | Delete note     |

---

## 📸 Screenshots

> Add screenshots here (optional but recommended)

```
Home Page
Create Note
Edit Note
```

---

## 💡 Key Concepts Used

- React Hooks (`useState`, `useEffect`)
- Client vs Server Components
- Next.js App Router
- REST API design
- MongoDB CRUD operations
- Controlled components (form handling)

---

## 🚀 Future Improvements

- 🔐 Authentication (Login/Signup)
- 🏷️ Tags & categories
- 🔍 Search & filter notes
- ☁️ Cloud deployment
- 🌙 Dark mode

---

## 👨‍💻 Author

**Shiv Kant**
GitHub: https://github.com/shivkantx

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
