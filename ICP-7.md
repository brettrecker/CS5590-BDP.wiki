# Cassandra(CQL Command Line)

## After installing JDK, Python, and Cassandra, I started the Cassandra server:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/running_cassandra.png)

## Next, in a new terminal, I created the employee keyspace:

### cqlsh> create keyspace employee with replication={'class':'SimpleStrategy', 'replication_factor':1};
### cqlsh> use employee;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/create_employee_keyspace.png)

## Then, within the employee keyspace, I created the employee table and loaded the data from the csv file:

### cqlsh:employee> create table employee (employee_id int PRIMARY KEY, department text, lastname text, years_with_company int, hiredate text, jobtitle text, salary int, managerid int);

### cqlsh:employee> copy employee (employee_id, department, lastname, years_with_company, hiredate, jobtitle, salary, managerid) from 'C:\Users\br030614\Downloads\employee\employee\employee_entries.csv' with delimiter='|' and header=true;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/create_employee_table_and_load_data.png)

## To ensure the data was loaded correctly I did 'select * from employee;'

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/select_all_from_employee.png)

# 1. List the empID, ename, jobtitle, and hiredate of employee from the employee table

### cqlsh:employee> select employee_id, lastname, jobtitle, hiredate from employee;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/task_1.png)

# 2. List the name, salary of the employees who are clerks.

### cqlsh:employee> select lastname, salary from employee where jobtitle='manager' allow filtering;
### (I changed to manager as there are no clerks)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/task_2.png)

# 3. List the name, job, salary of every employee joined on ‘february 18,2000’.

### cqlsh:employee> select lastname, jobtitle, salary from employee where hiredate='2000-02-18' allow filtering;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/task_3.png)

# 4. List name and annual salary of all the employees.

### cqlsh:employee> select lastname, salary from employee;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/task_4.png)

# 5. Display employees’ names, salary, and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.

### cqlsh:employee> select lastname, salary, managerid from employee where salary=45000 allow filtering;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/task_5.png)