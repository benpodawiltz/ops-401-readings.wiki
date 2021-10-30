# Understanding SQL Injection, Identification, and Prevention

__CAUTION ON TESTING SQL INJECTIONS__
* Test only with expressed permission or in an environment designed to do so
* Internal applications to an organization may be built with security not as a priority
* Developed before modern secruity practices
* May crash if tested with 'innocuous' SQL injection


## Why SQL Injection Matters
1. Standardized query language is dominant method of inserting, filtering, and retrieving information from a database
2. Limited requirements to exploit: internet connection, sql launguage, and a vulnerability

## SQL and SysAdmins
1. SysAdmins often required to setup and administer SQL servers


## What is SQL?
1. It is a "programming language unto itself"
2. Better described as command versus query run against the database
3. Query is better understood as a command when it comes to SQL injections
4. Piecharts, web browsers, server filesystems all can be manipulated with SQL injection
5. Use SQLite and example database to perform some commands to get use to the SQL query structure


## What is a database table?
1. Tables are fundamental building block of how data is structured in database
2. Similar to sheets: Each sheet is a list and the columns in that sheet are the attributes of the items in that list

### Basic SQL commands
1. Create, Read, Update, and Delete (CRUD) the data inside your tables
2. Common convention: SQL command words capitalized and to lowercase words that would change statement to statement (table names, options, etc)
> INSERT INTRO 
> "your-table-name"
> (column_name_1, column_name_2)
> VALUES
> (value_for_column_name_1, value_for_column_name_2)

3. CREATE, READ, UPDATE, DELETE follow link source for examples
4. How to Select Data: filtering - this is where the most common type of SQL injection attack occurs


## String concatenation the root of all evil
> String concatenation =  combining multiple smaller strings into one larger string
1. Can be manipulated to set values inside the database. 
2. Then when a query is passed to the field it will call on the previously set value or set values internally for manipulation later
3. Triggering a manipulated database storage of the value passed into it.

## How do Web Frameworks Prevent SQL Injection?
1. Web frameworks can incorporate security practices for thier programming language
2. Prevent SQL Injections attacks by providing easy methods of data querying
3. User specific sanitization countermeasures
    * strip NULL characters
    * line breaks
    * single quotes
4. Synatx for declaring SQL statement is supposed to look like before execution

## What's vulnerable to SQL injection attacks?
1. People are conditioned to use web browsers for navigating the web
2. SQLite has enabled free portable database suitable for things like mobile app development, Internet of Things Devices, Networking Equipment, and other items

**Both of these two advancements are responsible for everything having a web configuration interface backed by a database and everything being susceptible to SQL Injection atttacks**

    * Smart Home hubs can be compromised with overridden credentials and spyware
    * Network Equipment devices like routers and switches can be manipulated
    * Electric Sports cars have customer accounts compromised (but in the future could entail remote take over of vehicle)
    * iOS apps and the APIs are a new entry point for many SQL injection attacks
## What can Web Servers do to help?
1. Apache - ModSecurity provides coreset of rules that filter injection attacks
2. Nginx - open source web app firewall to prevent attacks and filter sql comment strings
3. Internet information server - IIS v7.0+ - filter inbound requests

## Is NoSQL Safe from SQL Injection?
> Catchall term for a variety of storage technologies that can complement of replace tradition relational database management systems
1. Document databases or Key/Value stores for simplified storage solutions
    * MongoDb, Redis, Memsql, Cassandra
2. Seperate 'SQL-like injection attacks' can be run on these databases using thier primary languages and structures like BSON (binary JSON request objects) with Javascript


## Defense in Depth Checklist for SQL Injection Attack?
1. Multiple layers of defensive measures
2. Database
    * suffcient database user permissions set
    * extraneous or unused database features disabled
    * database logging enabled
    * database backup
3. Application
    * filtering options
    * parameterization optioons
    * USing DB calls only when needed
    * Code lint check
4. Web Server/Firewall
    * WAF SQL injection pre-filters
    * rate-limit to prevent mass SQL injection attempts
    * Alert on sql injection pattern attempts

Source: https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1/
