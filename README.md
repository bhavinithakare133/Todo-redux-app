# ✅ TaskFlow – Todo App with Redux

A feature-rich task management app demonstrating Redux state management patterns with a clean, modern UI.

## 🚀 Live Demo
> Deploy on GitHub Pages or Vercel and add your link here

## 📸 Features
- ➕ Add tasks with priority levels (High / Medium / Low)
- 🏷️ Categorize tasks (Work, Personal, Learning, Health)
- ✅ Toggle task completion
- 🗑️ Delete individual tasks
- 🧹 Clear all completed tasks
- 🔍 Filter by All / Active / Done
- 📊 Live stats dashboard (total, active, done, % complete)
- 📈 Animated progress bar
- 📱 Fully responsive design

## 🛠️ Tech Stack
- HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Redux 4.x** for state management
- CSS Grid & Flexbox
- CSS Animations

## ⚡ Redux Architecture
```
User Action → dispatch(action) → Reducer → New State → Re-render UI
```

### Actions Used:
| Action | Description |
|---|---|
| `ADD_TASK` | Add a new task to the store |
| `TOGGLE_TASK` | Mark task as done/undone |
| `DELETE_TASK` | Remove a task |
| `CLEAR_COMPLETED` | Remove all completed tasks |
| `SET_FILTER` | Change the active filter |

## 📦 How to Run
```bash
# Clone the repo
git clone https://github.com/bhavinithakare133/todo-redux-app.git

# Open in browser
open index.html
# OR use Live Server in VS Code
```

## 📁 Project Structure
```
todo-redux-app/
├── index.html      # Main app (HTML + CSS + Redux JS)
└── README.md
```

## 👩‍💻 Author
**Bhavini Thakare** – Senior React / Frontend Developer
- LinkedIn: [linkedin.com/in/bhavini-thakare133](https://linkedin.com/in/bhavini-thakare133)
