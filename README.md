# To-Do List Application

A clean and modern to-do list web application built with Flask.

## Features

✅ **Add Tasks** - Quickly add new tasks to your list
✅ **Mark Complete** - Check off tasks as you complete them
✅ **Delete Tasks** - Remove tasks from your list
✅ **Persistent Storage** - Tasks are saved to a JSON file and persist across sessions
✅ **Duplicate Prevention** - Prevents adding the same task twice
✅ **Input Validation** - Empty tasks are not allowed
✅ **Modern UI** - Beautiful gradient design with smooth animations
✅ **Responsive Design** - Works great on mobile and desktop

## Installation

1. Clone or download this project
2. Create a virtual environment:
   ```bash
   python -m venv venv
   ```

3. Activate the virtual environment:
   - **Windows:**
     ```bash
     venv\Scripts\activate
     ```
   - **macOS/Linux:**
     ```bash
     source venv/bin/activate
     ```

4. Install dependencies:
   ```bash
   pip install flask
   ```

## Running the App

1. Navigate to the project directory
2. Activate the virtual environment (if not already activated)
3. Run the app:
   ```bash
   python app.py
   ```

4. Open your browser and go to: `http://localhost:5000`

## How to Use

- **Add a Task:** Type your task in the input field and click "+ Add"
- **Mark as Complete:** Click the checkbox next to a task to mark it done
- **Delete a Task:** Click the trash icon to remove a task
- All tasks are automatically saved and will persist even after closing the browser

## Technologies Used

- **Backend:** Flask (Python)
- **Frontend:** HTML, CSS, Jinja2 Templates
- **Storage:** JSON file

## Future Improvements

- Add user authentication
- Add task categories/tags
- Add due dates and reminders
- Add task priority levels
- Switch to database (SQLite/PostgreSQL)
- Add task search and filtering
