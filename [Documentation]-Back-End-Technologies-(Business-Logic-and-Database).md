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
![Layers](https://github.com/AlicjaA/EmployeeManagementSystem/blob/backend/Resources/Backend%20layers.png)

## Database
![Database diagram](https://github.com/AlicjaA/EmployeeManagementSystem/blob/backend/Resources/Database%20diagram.png)

While designing database we modeled after Adventure Works database [https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15]. 

The database is divided into five parts: 
* Logging part
* Agencies part
* Person part
* Human Resources part
* Skills part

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

    `public partial class Agency
    {
        public Agency()
        {
            Range = new HashSet<Range>();
        }

        public int AgencyId { get; set; }
        public string AgencyName { get; set; }

        public virtual ICollection<Range> Range { get; set; }
    }`

Having every database object represented in .Net project we created a generic repository for managing database CRUD operations. 

`    public class RepositoryBase<T> : IRepositoryBase<T> where T : class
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
`
 
## Web API