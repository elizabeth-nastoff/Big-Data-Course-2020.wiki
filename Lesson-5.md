This lesson involved using MySQL. After activating sql, the terminal now says "mysql>" on the command line. The first step was to use "Create database db1" to make an empty database. Say "use db1" then "create table <acad> ( ... )" to make a table with only column names in DB1. We then manually typed data into the data base with "inset into acad values( ... )". "select * from acad" let us view and confirm the data we just put in.

To import our table in HDFS we used the command:
"sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera--table acad--m 1" in the regular Cloudera terminal.

To export a table from hadoop to SQL, instead use:
"sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera--table < ... > --export-dir < ...path... >".

Part two gave us an HQL Script with data. Lines with DB needed to be commented out, but then running "hive -f tables-schemas.hql" places the table into hive

Now, creating a hive table from mySQL confused me. The command "LOAD DATA INPATH 'acad/' INTO TABLE emp;" would return an error. It would not recognize the path to the hadoop file. I think this is because It was looking at /user/root/acad/' and I couldnt figure out how to redirect it to the right path.

So, I made 'acad' a local file and loaded it into a hive table called "emp" that way.

To get the data from hive to SQL, first create a new table in SQL for the data. We used sqoop in the main terminal. the command ""sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera--table < empNew > --export-dir /user/hive/warehouse/emp -m 1". This worked no problem.

Part 3 - Issues

When I tried to move data from hive to SQL, just as done before, I was presented with errors. I made new tables, and after running the previous sqoop export command, the export failed. I'm unsure why, and my new sql tables were left empty. Next, when I tried to place an sql table into Hive, I got the same error saying "No files matching the hdfs://quickstart.cloudera:8020/user/root/filename"
