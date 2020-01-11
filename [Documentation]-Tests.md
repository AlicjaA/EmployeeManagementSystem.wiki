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
**Functional testing** is a quality assurance (QA) process and a type of black-box testing that bases its test cases on the specifications of the software component under test. Functions are tested by feeding them input and examining the output, and internal program structure is rarely considered (unlike white-box testing). Functional testing is conducted to evaluate the compliance of a system or component with specified functional requirements. Functional testing usually describes what the system does.

Modern IT companies are using dedicated software to run automated functional tests.
## Our approach - Selenium
Selenium is designed to automate web browser interaction. It is primarily used to write scripts for actions users might take on your website, testing site functionality much faster than you could by hand. A short Selenium test might confirm that the browser can load a page at all, while a more complex test could automate an entire journey from log-in to a shopping cart.

# Performance testing
## What is Performance Testing?
In the context of web development, performance testing entails using software tools to simulate how an application runs under specific circumstances. Quantitative performance testing looks at metrics like response time while qualitative testing is concerned with scalability, stability, and interoperability.

When the word “performance” is heard, most people immediately think of speed. Fast load times and response times are absolutely necessary these days, but you have to think about the bigger picture, which requires more than just clicking through all of your links to make sure they work. Just because everything works perfectly during production testing doesn’t mean that will be the case when your website is flooded with traffic.

## Types of Performance Tests

Although web page testing tools are helpful and can give you a quick overview of a website’s speed and overall performance, you should conduct a more thorough analysis using a variety of tests including:

**Load Tests:** Load tests look at how increased workload affects an application’s response time. For example, you can use load testing tools to see how your application performs with a certain number of simultaneous users. The purpose of load testing is to evaluate how your application behaves under normal working conditions.

**Stress Tests:** Also called fatigue tests, stress tests are similar to load tests, but they look at how an application performs outside the boundaries of normal working conditions. The goal of stress testing is to determine how many concurrent users or transactions the application can handle before it crashes. Load and stress tests can help you identify bottlenecks and decide how to best use your resources to accommodate more traffic.

**Spike Tests:** A spike test is a specific type of stress test used to simulate application performance when the workload increases rapidly and repeatedly.

**Endurance Tests:** Also called soak tests, endurance tests measure application performance over an extended period of time. Endurance tests can help you identify memory leaks and similar mishaps that occasionally occur.

**Scalability Tests:** Scalability tests assess how well your application responds to increased workloads. Unlike spike tests, scalability tests involve gradually increasing workload while monitoring the effects on performance. You may also find that your resource usage fluctuates while the workload stays the same.

**Volume Tests:** Also called flood tests, volume tests focus specifically on how your application performs while handling a large volume of data

## Our approach

We choose to use **Google Lighthouse** tool to test our system.

Lighthouse is an open-source, automated tool for improving the quality of web pages. You can run it against any web page, public or requiring authentication. It has audits for performance, accessibility, progressive web apps, SEO and more.

![Google Lighthouse](https://developers.google.com/web/tools/lighthouse/images/cdt-report.png)