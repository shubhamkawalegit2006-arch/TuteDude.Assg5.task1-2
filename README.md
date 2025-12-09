#Dictionary of students marks

student_marks = {'shubham':60,'tanu':57,'sushant':47,'vedant':58}

name = input("Enter the student's name: ")
marks = student_marks.get(name)

if marks is not None:
    print(f"{name} has scored {marks} marks.")
else:
    print(f"Student named '{name}' not found in the records.")



 # list slicing

numbers = list(range(1, 11))
first_five = numbers[:5]
reversed_first_five = first_five[::-1]

print("Original list (1 to 10):", numbers)
print("First five elements:", first_five)
print("Reversed first five elements:", reversed_first_five)
