📝 Enhanced To-Do App
A beginner-friendly Python project that demonstrates how to build a command-line To-Do application using file handling, functions, loops, and error handling.

📌 Description
This program lets you manage your tasks directly from the terminal. Tasks are saved permanently inside a file called task.txt, so they stay even after you close the program.
You can:

✅ Add a new task
📋 View all saved tasks
🗑️ Delete a specific task
🧹 Clear all tasks at once
🚪 Exit the program


🧠 Concepts Used
ConceptWhere It's Useddef functionsEach feature is its own functionFile handling (open, with)Reading and writing task.txtAppend mode "a"Adding tasks without overwritingWrite mode "w"Deleting / clearing tasksRead mode "r"Viewing saved tasksreadlines()Reading all tasks as a listwritelines()Writing a list back to the fileenumerate() with start=1Numbering tasks from 1list.pop()Removing a task by indexwhile True loopKeeping the menu runningtry / except ValueErrorHandling invalid inputos.path.exists()Auto-creating the file on first runif not tasks:Handling an empty task listcontinueRestarting the loop on bad input

💻 Code
pythonimport os

# Auto-create task.txt if it doesn't exist yet
if not os.path.exists("task.txt"):
    open("task.txt", "w").close()


def add_task():
    task = input("Enter your task: ")
    with open("task.txt", "a") as file:
        file.write(task + "\n")
    print("Task saved!")


def view_task():
    with open("task.txt", "r") as file:
        tasks = file.readlines()
    if not tasks:
        print("No tasks yet!")
        return
    for i, task in enumerate(tasks, start=1):
        print(f"{i}. {task.strip()}")


def delete_task():
    with open("task.txt", "r") as file:
        tasks = file.readlines()
    if not tasks:
        print("No tasks to delete.")
        return
    view_task()
    try:
        num = int(input("Enter task number to delete: "))
        if num < 1 or num > len(tasks):
            print("Invalid number.")
            return
        tasks.pop(num - 1)
        with open("task.txt", "w") as file:
            file.writelines(tasks)
        print("Task deleted!")
    except ValueError:
        print("Please enter a valid number.")


def clear_task():
    with open("task.txt", "w") as file:
        file.write("")
    print("All tasks cleared!")


while True:
    print("\n1. Add task")
    print("2. View tasks")
    print("3. Delete a task")
    print("4. Clear all tasks")
    print("5. Exit")
    try:
        choice = int(input("Enter your choice: "))
    except ValueError:
        print("Please enter a number.")
        continue
    if choice == 1:
        add_task()
    elif choice == 2:
        view_task()
    elif choice == 3:
        delete_task()
    elif choice == 4:
        clear_task()
    elif choice == 5:
        break
    else:
        print("Invalid choice, try again.")

▶️ Example Output
1. Add task
2. View tasks
3. Delete a task
4. Clear all tasks
5. Exit
Enter your choice: 1
Enter your task: Learn Python
Task saved!

Enter your choice: 1
Enter your task: Build a project
Task saved!

Enter your choice: 2
1. Learn Python
2. Build a project

Enter your choice: 3
1. Learn Python
2. Build a project
Enter task number to delete: 1
Task deleted!

Enter your choice: 2
1. Build a project

Enter your choice: 5

🚀 How to Run
1. Make sure Python is installed:
bashpython --version
2. Clone or download this repository, then run:
bashpython todo.py

No external libraries needed — this project uses Python's built-in modules only.


📁 File Structure
📂 enhanced-todo-app/
├── todo.py       # Main program
├── task.txt      # Auto-created on first run (stores your tasks)
└── README.md     # This file
