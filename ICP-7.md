Cassandra(CQL Command Line)

After installing JDK, Python, and Cassandra, I started the Cassandra server:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/running_cassandra.png)

Next, in a new terminal, I created the employee keyspace:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/create_employee_keyspace.png)

Then, within the employee keyspace, I created the employee table and loaded the data from the csv file:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/create_employee_table_and_load_data.png)

To ensure the data was loaded correctly I did 'select * from employee;'

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-7/Screenshots/select_all_from_employee.png)