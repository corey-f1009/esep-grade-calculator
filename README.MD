# ESEP Grade Calculator

This library is a simple utility to calculate a final grade.

This library allows you to create an instance of a grade calculator
which you can then add grades to using a built-in function. 

There are three types of grades: Assignment, Essay, Exam. 

Grades are composed of an assignment name, integer grade value, and type. 

Grades of the same type are averaged together and multiplied by a 
specific statically defined weight based on their type. 

The product of this is the final grade which can also be retrieved
using a function of the grade calculator instance.

Unit test cases for this utility are featured in the test file. 

Runtime requirements:
Golang 1.24+

Run unit tests:
```
cd grade-calculator/
go test ./...
```

Run unit tests with code coverage:
```
cd grade-calculator/
go test -coverprofile=coverage.txt ./...
```
