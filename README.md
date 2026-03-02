# ✅ Final Polished To-Do List Application (Flask)

A fully functional and polished To-Do List web application built using **Flask**, **SQLite**, and **Bootstrap**.

This application allows users to manage daily tasks efficiently with authentication, priority tagging, progress tracking, search functionality, and a responsive UI with Light/Dark mode support.

---

## 🚀 Features

- 🔐 User Registration & Login (Authentication)
- ➕ Add new tasks
- ✏ Edit tasks using Bootstrap modal popup
- 🗑 Delete tasks
- 🔄 Toggle task status (Pending / Completed)
- 🎯 Priority levels with color badges:
  - 🟢 Low
  - 🟡 Medium
  - 🔴 High
- 📊 Dashboard statistics:
  - Total Tasks
  - Completed Tasks
  - Pending Tasks
- 📈 Dynamic progress bar
- 🔍 Search functionality
- 🌙 Light / Dark mode toggle
- 🧑 Clean, responsive Bootstrap UI

---

## 🛠 Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Core programming language |
| Flask | Backend web framework |
| SQLite | Lightweight database |
| SQLAlchemy | ORM for database management |
| Flask-Login | Authentication handling |
| Bootstrap 5 | UI styling and responsiveness |

---

## ⚙️ How It Works

1. Users register and log in securely.
2. Tasks can be created with:
   - Title
   - Description
   - Due date
   - Priority level
3. Tasks can be edited via modal popup.
4. Status can be toggled between Pending and Completed.
5. Dashboard dynamically updates:
   - Total count
   - Completed count
   - Pending count
   - Progress percentage

---

## ▶️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Final_Polished_ToDo_App.git
cd Final_Polished_ToDo_App
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Run the Application

```bash
python app.py
```

Open in browser:

```
http://127.0.0.1:5000
```

---



```markdown
## 📸 Screenshots

### 🔐 Login Page
![Login](screenshots/login.png)

### 🏠 Homepage
![Homepage](screenshots/homepage.png)

### ➕ Add Task
![Add Task](screenshots/add_task.png)

### ✏ Edit Task (Modal)
![Edit Task](screenshots/edit_task.png)

### 🔍 Search Mode
![Search Mode](screenshots/search_task.png)

---

## 🔮 Future Improvements

- Due date reminders
- Task filtering (All / Completed / Pending)
- Drag-and-drop task ordering
- Email notifications
- REST API integration
- Deployment to cloud platform

---

## 📄 License

This project is developed for educational purposes.