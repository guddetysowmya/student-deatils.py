# student-deatils
# Student Result Management System
# Python + File Handling

FILE_NAME = "students.txt"

# Function to calculate grade
def calculate_grade(avg):
    if avg >= 90:
        return "A+"
    elif avg >= 75:
        return "A"
    elif avg >= 60:
        return "B"
    elif avg >= 40:
        return "C"
    else:
        return "Fail"

# Function to add student data
def add_student():
    name = input("Enter Student Name: ")
    marks1 = int(input("Enter Python Marks: "))
    marks2 = int(input("Enter Java Marks: "))
    marks3 = int(input("Enter DBMS Marks: "))

    total = marks1 + marks2 + marks3
    average = total / 3
    grade = calculate_grade(average)

    # Store data in dictionary
    student = {
        "Name": name,
        "Python": marks1,
        "Java": marks2,
        "DBMS": marks3,
        "Total": total,
        "Average": average,
        "Grade": grade
    }

    # Save data into file
    with open(FILE_NAME, "a") as file:
        file.write(str(student) + "\n")

    print("Student Record Saved Successfully!\n")

# Function to display all student records
def display_students():
    try:
        with open(FILE_NAME, "r") as file:
            data = file.readlines()

            if len(data) == 0:
                print("No Records Found")
            else:
                print("\n----- Student Records -----")
                for line in data:
                    print(line.strip())

    except FileNotFoundError:
        print("File Not Found")

# Main Program
while True:
    print("\n===== Student Result Management System =====")
    print("1. Add Student")
    print("2. Display Students")
    print("3. Exit")

    choice = input("Enter Your Choice: ")

    if choice == "1":
        add_student()

    elif choice == "2":
        display_students()

    elif choice == "3":
        print("Program Exited")
        break

    else:
        print("Invalid Choice")
