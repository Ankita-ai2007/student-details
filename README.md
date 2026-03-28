# student-details
students = []

def add_student():
    name = input("Enter student name: ")
    marks = input("Enter marks: ")
    students.append({"name": name, "marks": marks})
    print("Student added successfully!")

def view_students():
    if not students:
        print("No records found.")
    else:
        for i, student in enumerate(students):
            print(i+1, student["name"], "-", student["marks"])

def delete_student():
    view_students()
    index = int(input("Enter student number to delete: ")) - 1
    if 0 <= index < len(students):
        students.pop(index)
        print("Student deleted!")
    else:
        print("Invalid choice.")

while True:
    print("\n1. Add Student\n2. View Students\n3. Delete Student\n4. Exit")
    choice = input("Enter choice: ")

    if choice == "1":
        add_student()
    elif choice == "2":
        view_students()
    elif choice == "3":
        delete_student()
    elif choice == "4":
        break
    else:
        print("Invalid choice")
