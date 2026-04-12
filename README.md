## Student Marks Calculator (Python Project)

## Features
* Add student details (Name, Roll Number, Marks)
*  View all student records in a table format
*  Automatic grade calculation based on marks:
   A+ (90–100)
   A (80–89)
   B (70–79)
   C (60–69)
   F (Below 60)

## Technologies Used
 Python (Core Programming)
 Data Structures (List & Dictionary)

## How to Run
Install Python (if not installed)
Copy the code 
student_calculator.py
Open terminal / command prompt
Run the program:

## How It Works
Program starts with an empty list called students
A while loop runs continuously to show menu options
User selects an option.

* Option 1 (Add Student):
Takes name, roll number, and marks as input
Stores data in a dictionary
Appends it to the students list

* Option 2 (View Students):
Checks if list is empty
Displays student details in table format
Calculates grade using conditions (if-elif-else)

* Option 3 (Exit):
Stops the program
Invalid input shows an error message

## Source Code
```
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
```

## Output
```
===== Student Marks Calculator =====
1. Add Student
2. View Students
3. Exit
Enter your choice: 1

Enter student name: Ayush 
Enter roll number: 157
Enter marks (0-100): 85
Student added successfully!

===== Student Marks Calculator =====
1. Add Student
2. View Students
3. Exit
Enter your choice: 2

Roll | Name | Marks | Grade
----------------------------
157 | Ayush | 85.0 | A
```

## Author
Ayush Singh
GitHub: https://github.com/ayush893singh
