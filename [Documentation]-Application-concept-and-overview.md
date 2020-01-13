In order to fulfill the thesis statement we design an application, which provide skills management features as well as feature focused on providing the framework to appraisal meetings. The whole concept is described below by the main view use case diagram:
![UseCaseMain](https://github.com/AlicjaA/EmployeeManagementSystem/blob/master/documentation/ems_diagrams/Main%20UseCase%20Diagram.jpg)
According to what can be seen on the diagram, the application provide functionality to empower skill based employee management. 
## Job Position Feature
First of all HR user is in charge to define job positions and  assign skills needed for successful performance. Detailed view of this functionality is shown below.
![UseCaseJobPosition](https://github.com/AlicjaA/EmployeeManagementSystem/blob/master/documentation/ems_diagrams/Manage%20Positions/Manage%20Positions%20UseCase%20Diagram.jpg)
Every skill assigned to the job position is described by the level of mastery, which is required on this position.
Skills are also used to describe employee competency.
![UseCaseEmployee](https://github.com/AlicjaA/EmployeeManagementSystem/blob/master/documentation/ems_diagrams/Manage%20Employees/Manage%20Employees%20UseCase%20Diagram.jpg)
According to the fact, that in IT work environment line managers are consider to be more able to assess employee skills than HR, in this model HR worker is responsible for registering new employee in the system, but skills can be assigned to employee by managers or as a result of passing competency test by the employee (assess skills).

## Job Agencies Management 

Nowadays most IT companies and IT departments take advantage of Job Agencies offering IT professionals who temporary extends delivering ability. Following this trend we provide functionality to manage Agences and their employees. 
![UseCaseAgencies](https://github.com/AlicjaA/EmployeeManagementSystem/blob/master/documentation/ems_diagrams/Manage%20Work%20Agencies/Manage%20Work%20Agencies%20UseCase%20Diagram.jpg)

## Learning and Assessment Feature

Every user with role employee is provided with possibility to take part in learning. We are planning to connect with Linkedin Learning Api for course access and reporting and Linkedin Test Score Api for skills assessment.

## Appraisal Meeting Feature
 
Moreover in order to providing structure to appraisal meetings managers and employees user roles can document the meeting summaries and results by notes functionality - mentioned above on the main diagram. Every note is visible both to the manager and employee and can be comment by them.

## Reporting Feature
In our development plans we are focused on providing state-of-art analytics tool for employee - job position matching, job position accuracy measure as well as standard HR reports (eg. courses taken, assessment score).  We plan to employ machine learning to enhance employee succesfull performance and sills job fitting.