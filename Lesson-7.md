Lesson 7 - Cassandra

**Installation and setting up**

For me, getting Cassandra running was the hardest part. First I downloaded Python 2.7 and checked to make sure I already had Java and JDK installed. So next I downloaded Cassandra, extracted the files and added "CASSANDRA_HOME" as an environmental variable with it's path.

In my Windows command folder, I located my file "...appache-cassandra-3.11.6\bin" and entered "cassandra.bat -f" to start the Cassandra Server. But I kept getting an error saying "Unrecognized VM option 'UseParNewGC' which involved garbage collection. I noticed this is because I'm using JDK 14.0.1 instead of the 1.8 version. I think there is a way to disregard this error, but I went ahead and installed JDK 1.8 instead. Next I had to go into the advanced system setting in my control panel and create a system variable "JAVA_HOME" with the path for JDK 1.8 as the value.

Now I can open a new terminal as administrator and run the command "cassandra.bat -f" in \bin to start the server:

![](https://github.com/elizabeth-nastoff/Lesson7/blob/master/Screenshots/StartServer.png)

In a new terminal running as administrator, I navigated to "apache-cassandra-3.11.6\bin" again and typed "cqlsh" to start the Cassandra shell. Now I recieved an error saying "Can't detect python version cqlsh" I solved this By copying the contents of my Python 2.7 file into "apache-cassandra-3.11.6\bin"

Here the shell opened:

![](https://github.com/elizabeth-nastoff/Lesson7/blob/master/Screenshots/StartCQLSH.png)


**Making a table**

1. Create Keyspace:

"create keyspace test with repication = {'class': 'SimpleStrategy' , 'replication_factor' : 3};"

2. DESK KEYSPACE:

The command "DESK test;" will show your keyspace to confirm it was created

3. USE KEYSPACE:

"USE test;" changes the terminal to say "cqlsh:test>" so we are now working within that keyspace.

4. Create table:

"create table emp(employee_id int primary key, department text, lastname text, years_with_company int, hiredate text, jobtitle text, salary int, manager int);"

5. Copy table: 

"Copy emp(employee_id, department, lastname, years_with_company, hiredate, jobtitle, salary, managerid) from 'C:\....\employee_entries.csv'  with delimiter = '|' and header = TRUE;"

Now our data from the csv file is loaded into our new table.

![](https://github.com/elizabeth-nastoff/Lesson7/blob/master/Screenshots/CreateTable.png)


**Running Queries**

1. Showing employee id, last name, and hire date of all employees. 
![](https://github.com/elizabeth-nastoff/Lesson7/blob/master/Screenshots/Quaries/Q1.png)

2. Shows last name and salary with employees with the job title of clerk. I noticed there were no clerks, so I additionally ran it with managers. Here I also noticed "ALLOW FILTERING" had to be added to the command.

![](https://github.com/elizabeth-nastoff/Lesson7/blob/master/Screenshots/Quaries/Q2.png)

3. shows last name and salary of employees that had a start date of Feb, 12, 2000:

![](https://github.com/elizabeth-nastoff/Lesson7/blob/master/Screenshots/Quaries/Q3.png)
4. Last names and salaries of all employees:

![](https://github.com/elizabeth-nastoff/Lesson7/blob/master/Screenshots/Quaries/Q4.png)

5. shows name, salary, and manager id for employees with a salary equal to 45,000:

![](https://github.com/elizabeth-nastoff/Lesson7/blob/master/Screenshots/Quaries/Q5.png)
**References:**
https://medium.com/@sushantgautam_930/simple-way-to-install-cassandra-in-windows-10-6497e93989e6