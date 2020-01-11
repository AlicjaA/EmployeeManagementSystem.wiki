# Tools selection part  

Choosing the right tools for business logic and database is an important part of a process.
Current two main options are Java and C# languages and accordingly Java EE and .NET platforms. 
We've chosen Microsoft's .Net Core platform over Oracle's Java. Following, for the database we naturally chose MSSQL, since it's very simple to connect .Net application with MSSQL database. 

.Net Core is a newer technology, it's great for cross-platform needs, targeting microservices, using Docker containers, high-performance and scalable systems. [https://docs.microsoft.com/en-us/dotnet/standard/choosing-core-framework-server]
.Net core is an open-source software framework so it becomes easy for the enterprises and developers as well individually to build apps with it.
The security is always a major concern for an open-source platform like Java as there is a lack of professional support.
On the other hand, .Net is an all in all platform, so its security is the responsibility of Microsoft. It is efficient to offer all-time support to its enterprise clients. [https://towardsdatascience.com/java-vs-net-who-will-reign-in-the-future-1ea02c8f5a95]

# Project description part 
Our back-end application can be divided into three parts:

1. Database
2. Business Logic
3. Web API

## Components diagram
//TO BE REPLACED
![Layers](https://github.com/AlicjaA/EmployeeManagementSystem/blob/backend/Resources/Backend%20layers.png)

## Class diagram
![Class diagram](https://github.com/AlicjaA/EmployeeManagementSystem/blob/backend/Resources/ClassDiagram1.png)

## Database
![Database diagram](https://github.com/AlicjaA/EmployeeManagementSystem/blob/backend/Resources/Database%20diagram.png)

While designing database we modeled after Adventure Works database [https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15]. 

The database is divided into five parts: 
* Logging part (grey rectangle)
* Agencies part (yellow rectangle)
* Person part (blue rectangle)
* Human Resources part (purple rectangle)
* Skills part (green rectangle)

### Logging part
Here are tables containing logs.

### Agencies part
Here are tables for works agencies and employee id ranges.

### Person part
Here are tables containing personal data like address, phone number or password. 

### Human resources part 
Here are tables related to employees and candidates data like job position, department, CV or employee notes. 

### Skills part
Here are tables related to skills assessment. You can find here skills  required for current position and skills that an employee has, both containing a level of those skills. 

## Business Logic

It's a core of our application. 
We used reverse engineering tool provided in .Net Core framework to create database tables representations. This process is called scaffolding. [https://docs.microsoft.com/en-us/ef/core/managing-schemas/scaffolding] 
Here's an exaple of scaffolded Agencies table: 

    public partial class Agency
    {
        public Agency()
        {
            Range = new HashSet<Range>();
        }

        public int AgencyId { get; set; }
        public string AgencyName { get; set; }

        public virtual ICollection<Range> Range { get; set; }
    }

Having every database object represented in .Net project we created a generic repository for managing database CRUD operations. [https://deviq.com/repository-pattern/]

    public class RepositoryBase<T> : IRepositoryBase<T> where T : class
    {
        private readonly EmployeeManagementSystemContext _dbContext;

        public RepositoryBase(EmployeeManagementSystemContext dbContext)
        {
            _dbContext = dbContext;
        }

        public virtual T GetById(int id)
        {
            return _dbContext.Set<T>().Find(id);
        }

        public virtual IEnumerable<T> List()
        {
            return _dbContext.Set<T>().AsEnumerable();
        }

        public virtual IEnumerable<T> List(System.Linq.Expressions.Expression<Func<T, bool>> predicate)
        {
            return _dbContext.Set<T>()
                   .Where(predicate)
                   .AsEnumerable();
        }

        public void Add(T entity)
        {
            _dbContext.Set<T>().Add(entity);
            _dbContext.SaveChanges();
        }

        public virtual void Edit(T entity)
        {
            _dbContext.Entry(entity).State = EntityState.Modified;
            _dbContext.SaveChanges();
        }

        public void Delete(T entity)
        {
            _dbContext.Set<T>().Remove(entity);
            _dbContext.SaveChanges();
        }
    }

Usage of generic repository has grately reduced amount of code we needed to develop. Insead of creating one repository per table representing class, we have one repository and use it for every object. 
 
Having developed a way to communicate with database we were able to proceed with web API

## Web API (still under development)

Is responsible for communicating with front-end layer of our app. 
It consists of controllers, whose role is to forward communication between business logic and front-end layer. 
It represents data as Json formatted strings, and accepts input data as Json formatted strings. For example calling for agency with Id = 5 will return following result: 

{
agencyId: 5,
agencyName: "Testowa",
range: [ ]
}

# Plans for future development
There are still a few things to be done in our project. 
* Authentication and authorisation business logic
* Extended development of web API

In future we plan to connect our application with 2 API's 
1. Soft skills measurement API (eg. Galloup test)
2. Hard skills measurement API (eg. LinkdedIn skills tests)

Having those API's connected we'll be able to propose better assignment employees to a job position, based not only on their knowledge, but also taking into account their personality.