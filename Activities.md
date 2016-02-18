#Activities
[Home Screen](#home_screen)

| Class | Category | Assignment |
|---|---|---|
| [View](#view_class) | [View](#view_category) |  [View](#view_assignment) |
| [Edit](#edit_class) | [Edit](#edit_category) | [Edit](#edit_assignment) |


###Home Screen
* Display the list of classes with the following information for each class:
  * Name of class
  * Weight of class (number of credit hours)
  * Current grade
  * Amount of time spent on the class
* Transition to the [View Class](#view_class) activity when a class name is selected.

###View Class
* Display a list of categories (Homework, Quizzes, etc.) in the class with the following information for each class:
  * Name (Homework, Quizzes, etc)
  * Weight of category
  * Current grade
  * Amount of time spent on assignments in category
* Transition to the [View Category](#view_category) activity when a category is selected.
* Transition to the [Edit Class](#edit_class) activity when an edit button is selected.

###View Category
* Display list of assignments within the category with the following information for each assignment
  * Name (Homework 1 ...)
  * Weight of Assignment
  * Time spent on assignment
* Transition to the [View Assignment](#view_assignment) activity when an assignment is selected.
* Transition to the [Edit Category](#edit_category) activity when an edit button is selected.

###View Assignment
* Display
  * Time spent
  * Grade
* Stop watch for recording time spent on the assignment
* Transition to the [Edit Assignment](#edit_assignment) activity when an edit button is selected.

###Edit Class
* Change the following information regarding the class
  * Name
  * Weight (Number of credit hours)
  * Grading Scale

###Edit Category
* Change the following information regarding the category
  * Name
  * Weight
  * Is Bonus

###Edit Assignment
* Change the following information regarding the assignment
  * Grade received
  * Weight
  * Manually enter the time spent
  * Calendar reminder