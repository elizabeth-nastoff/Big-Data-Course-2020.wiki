### Lesson 10 - Spark: Data frames and SQL

For this Lesson, it was unclear to me if I should work in IntelliJ or in the shell. So, I did a bit of both. In both ways, I used Scala to work with Spark. 

## Creating a Data Frame

After creating a new Scala project in IntelliJ, I edited my build.sbt file to include these library dependencies: 

![](https://github.com/elizabeth-nastoff/Lesson-10/blob/master/screenshots/Build.png)

After placing my CSV data file into my project, I began to create the Data Frame. Here is how that looked for me:

![](https://github.com/elizabeth-nastoff/Lesson-10/blob/master/screenshots/create_df.png)

In my Windows PowerShell, I used commands very similar to the code in my IntelliJ project. However, I found it odd the Data Frame did not format it's self as nicely in the shell. I suppose that's because there are many columns in this set. But it does make it harder to read.

![](https://github.com/elizabeth-nastoff/Lesson-10/blob/master/screenshots/Shell_CreateDF.png)

### Check for duplicates 

I used the function distinct() on my Data frame, creating a second DF with a different name. I had it print out the size of both Data frames, and it returned the same count of 1259, so i believe there are no duplicate rows.

![](https://github.com/elizabeth-nastoff/Lesson-10/blob/master/screenshots/check_duplicates.png)

### Order By

Here I changed the order of the Data Frame. With the Order by function, this DF is listed alphabetically by Country.

![](https://github.com/elizabeth-nastoff/Lesson-10/blob/master/screenshots/Order_by.png)

### Group by

Next I made a new Data Frame that counted the results in the Treatment collumn. I used to the group by and count functions to see this.

![](https://github.com/elizabeth-nastoff/Lesson-10/blob/master/screenshots/group_by.png)

### Shell Queries

Now working in the Spark Shell, I used commands to select particular pieces of data from the DF. Here, I had it list all the different countries listed. This does not count their occurrences and only lists each country once. 

![](https://github.com/elizabeth-nastoff/Lesson-10/blob/master/screenshots/Shell_Q1.png)

For this part, I used the group by function to list all the posible answers to "Seek_Help" and the count for each answer. Here are the results

![](https://github.com/elizabeth-nastoff/Lesson-10/blob/master/screenshots/Shell_Q2.png)
