# To-Do-list
# Simple To-Do List Program

tasks = []

while True:
    print("\n----- TO-DO LIST -----")
    print("1. Add Task")
    print("2. View Tasks")
    print("3. Delete Task")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        task = input("Enter a task: ")
        tasks.append(task)
        print("Task added successfully!")

    elif choice == "2":
        if len(tasks) == 0:
            print("No tasks available.")
        else:
            print("\nYour Tasks:")
            for i, task in enumerate(tasks, start=1):
                print(i, ".", task)

    elif choice == "3":
        if len(tasks) == 0:
            print("No tasks to delete.")
        else:
            print("\nYour Tasks:")
            for i, task in enumerate(tasks, start=1):
                print(i, ".", task)

            task_number = int(input("Enter task number to delete: "))

            if 1 <= task_number <= len(tasks):
                deleted_task = tasks.pop(task_number - 1)
                print("Deleted:", deleted_task)
            else:
                print("Invalid task number.")

    elif choice == "4":
        print("Thank you for using To-Do List!")
        break

    else:
        print("Invalid choice. Please try again.")
        OUTPUT:----- TO-DO LIST -----
1. Add Task
2. View Tasks
3. Delete Task
4. Exit

Enter your choice: 1
Enter a task: Complete Python project
Task added successfully!

----- TO-DO LIST -----
1. Add Task
2. View Tasks
3. Delete Task
4. Exit

Enter your choice: 1
Enter a task: Study for exam
Task added successfully!

----- TO-DO LIST -----
1. Add Task
2. View Tasks
3. Delete Task
4. Exit

Enter your choice: 2

Your Tasks:
1 . Complete Python project
2 . Study for exam

----- TO-DO LIST -----
1. Add Task
2. View Tasks
3. Delete Task
4. Exit

Enter your choice: 3

Your Tasks:
1 . Complete Python project
2 . Study for exam
Enter task number to delete: 2
Deleted: Study for exam

----- TO-DO LIST -----
1. Add Task
2. View Tasks
3. Delete Task
4. Exit

Enter your choice: 4
Thank you for using To-Do List!
