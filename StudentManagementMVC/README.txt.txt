STUDENT INFORMATION: 
Name: Trương Lê Hiếu Trung
Student ID: ITITWE21091
Class: Web Application Development_S1_2025-26_G01_lab02

COMPLETED EXERCISES: 
[x] Exercise 5: Search 
[x] Exercise 6: Validation 
[x] Exercise 7: Sorting & Filtering 
[x] Exercise 8: Pagination 
[ ] Bonus 1: Export Excel

MVC COMPONENTS:
Model: Student.java – defines student fields, constructors, getters/setters

DAO: StudentDAO.java – handles CRUD, search, sort, filter, and optional pagination

Controller: StudentController.java – routes actions, validates input, calls DAO, forwards to JSP views

Views: student-list.jsp (list + sort + filter + pagination), student-form.jsp (create/update form with validation messages)


FEATURES IMPLEMENTED:

All CRUD operations

Search functionality

Server-side validation

Sorting by columns

Filter by major


KNOWN ISSUES:

Sorting, filtering, and pagination do not combine together (only one feature at a time)

Major list is hardcoded instead of loaded from database

Validation messages disappear after page refresh


EXTRA FEATURES:

Pagination (LIMIT + OFFSET)

Sort direction indicators (▲ ▼)

Preserve selected filter and sort state on UI

Delete confirmation popup

Display “Showing page X of Y”

TIME SPENT:
Approximately 10–12 hours total.