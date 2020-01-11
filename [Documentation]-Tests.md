# Unit tests

## Brief introduction to unit testing
In the software development process Unit Tests basically test individual parts ( also called as Unit ) of code (mostly methods) and make it work as expected by programmer. A Unit Test is a code written by any programmer which test small pieces of functionality of big programs. Performing unit tests is always designed to be simple, A "UNIT" in this sense is the smallest component of the large code part that makes sense to test, mainly a method out of many methods of some class. Generally the tests cases are written in the form of functions that will evaluate and determine whether a returned value after performing Unit Test is equals to the value you were expecting when you wrote the function. The main objective in unit testing is to isolate a unit part of code and validate its to correctness and reliable. 

## Unit tests in our project (in development)
In our project we are using unit tests  in two main reasons: 
1. Testing CRUD operations on database

![unit tests](https://github.com/AlicjaA/EmployeeManagementSystem/blob/backend/Resources/unit%20testsPNG.PNG)

Thanks to this tests we can be sure that database connection is working properly and every database table is properly mapped in business logic. 

2. Testing validation errors (in development)

Thanks to this tests we are sure that our system properly checks whether data to be inserted to database is valid.

# Automatic functional tests

## Selenium... 

# Performance testing