# Student-Marks-Calculator
# Simple Student Marks Calculator

students = [ ]

while True:
    print("\n===== Student Marks Calculator =====")
    print("1. Add Student")
    print("2. View Students")
    print("3. Exit")
    
    choice = input("Enter your choice: ")

    if choice == "1":
        name = input("Enter student name: ")
        roll = input("Enter roll number: ")
        marks = float(input("Enter marks (0-100): "))
        students.append({"name": name, "roll": roll, "marks": marks})
        print("Student added successfully!")

    elif choice == "2":
        if not students:
            print("No students found.")
        else:
            print("\nRoll | Name | Marks | Grade")
            print("----------------------------")
            for s in students:
                marks = s["marks"]
                if marks >= 90:
                    grade = "A+"
                elif marks >= 80:
                    grade = "A"
                elif marks >= 70:
                    grade = "B"
                elif marks >= 60:
                    grade = "C"
                else:
                    grade = "F"
                print(f"{s['roll']} | {s['name']} | {marks} | {grade}")

    elif choice == "3":
        print("Exiting program...")
        break

    else:
        print("Invalid choice. Try again.")
