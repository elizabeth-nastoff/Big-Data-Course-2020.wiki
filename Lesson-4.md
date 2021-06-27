In this Lesson we are creating Hive Tables and Perform Queries for Use Case on our data set. The data table was created with the command

hive> create table petrol (distributer_idSTRING,distributer_nameSTRING,amt_INSTRING,amy_OUTSTRING,vol_ININT,vol_OUTINT,yearINT)  row  format delimited fields terminated by ‘,’ stored as textfile;

and then the text was loaded in with 
hive> load data local inpath '/home/cloudera/workspace/HadoopData/petrol.txt' into table petrol;

Now we can easily use perform Queries. This reference [1] additionally provides examples of Order by, Group by, Sort by, Cluster by, and Distribute by. My screenshots in "Part_1_Hive_queries.docx" show exactly what I did and the output for each command. For example, This line gave us the sum of all the petrol sold (vol_OUT) by each distributer.

hive> SELECT distributer_name, SUM(vol_OUT) FROM petrol GROUP BY distributer_name.


[1] https://www.guru99.com/hive-queries-implementation.html#1