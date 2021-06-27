### Big Data Exam 2 Project 

## Part 1 - Hadoop MapReduce Algorithm

* Gabriella Willis: https://github.com/gabriellawillis/BigData/wiki/Exam-2-Part-1:-Facebook-Friends

## Part 2 - Spark Data Frames

* Elizabeth Nastoff: (here) https://github.com/elizabeth-nastoff/Exam_2/wiki

* Jun Yang: https://github.com/jun0405/CS490/wiki/Lab-2

## Part 3 - Spark Streaming Task

* Uyen Dang: https://github.com/uyendang/CS5590---Big-Data-Programming/wiki/Project-2

## Part 4 - Spark Graphx Task

* Brett Recker: https://github.com/brettrecker/CS5590-BDP/wiki/Project-based-Exam-%232

# Part 2 - Spark Data Frames

### DataSet used

https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv

### Technology used

* Windows 10 machine
* IntelliJ IDEA
* Spark 2.1.0
* Scala 2.11.8
* GitHub Desktop
* Winutils (Hadoop)
* Java and JDK

## Setting up

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Set_up.png)

Here you can see I used these three imports
* org.apache.spark.sql.SparkSession
* org.apache.spark.sql.types._
* org.apache.spark.sql.functions._

After some spark nationalizations, I created a custom schema. This is for my World Cups Data Frame. So now, some columns have the Struct Type of float and integer. 

Here are my Imported DataFrames. I chose to use all three FIFA datasets provided.

df_world_cups:

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/World_cup_show.png)

df_matches: 

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Matches_show.png)

df_players:

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Players_show.png)

## Preform 10 questions

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/all.png)

1. List the stadiums by how many matches they held. Which held the most matches?

val counted = df_matches.groupBy('Stadium).count().sort($"count".desc).show()

Here you can see just there was a lot of null data. Many of the matches did not include a stadium

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Q1_show.png)

2. Show a list of players and the initials of their team

val Q2 = df_players.select("Player Name","Team Initials").show()

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Q2_show.png)

3. In which wold cups did the hosting country win?

val Q3 = df_world_cups.filter("Country == Winner").show()

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Q3.png)

4. show the data given for world cups taking place after the year 2000

val Q4 = df_world_cups.filter(df_world_cups("Year") > 2000).show

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Q4.png)

5. show the count, mean, std dev, min, and max attendance for the world cup data

val Q5 = df_world_cups.describe("Attendance").show()

I thought the describe function was very convenient. It easily produces a few numerical results for a data column. 

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Q5_show.png)

6. sort the world cups by the most goals scored

val Q6 = df_world_cups.sort($"GoalsScored".desc).show()

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Q6.png)

7. Which referees have done the most games?

val Q7 = df_matches.groupBy('Referee).count().sort($"count".desc).show()

Here is another example of having many null results.

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Q7_show.png)

8. show matches with attendance greater than 100,000

val Q8 = df_matches.filter("Attendance > 100000").show()

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Q8.png)

9. How many different teams have participated in FIFA?

Q9 = df_matches.select(countDistinct("Home Team Name")).show()

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Q9_show.png)

10. what is the average number of matches played for a world cup?

val Q10 = df_world_cups.agg(avg("MatchesPlayed")).show()

![](https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/Q10_show.png)

 
## Final Questions

### 1. Explain the idea of your work done for this Exam briefly

This exam covered the topics discussed in the second half of this course. Module two has been all about exploring Spark Programming. My portion of setting up a Data Frame has been vital to our work with Spark. The DataFrames API easily organized data sets into rows and columns, which you can then preform Operations on to view specified information. Which is what I did for the Project.

### 2. Explain the usage of the above all questions in today's World

Big Data technologies have been a vital tool for businesses across the board. The first portion of this project is to compute Facebook mutual friends, which is a pretty straightforward real world application. Next, DataFrames provide convenient data analysis. By preforming operations and functions, businesses can use large data sets to answer questions. Additionally, Graphx presents useful information and is good for finding patterns in data. Lastly, Streaming provides the ability to analyze big data in real time. Streaming applications have grown popular, so software like this should be in demand.

### 3. Mention the portion of the project clearly which you have worked

I worked on task 2 : Spark Data Frames parts a and b

### 4. What challenges you faced during the devlopment process.

I discussed this below and included a picture of an issue I ran into

### 5. Explain the milestones of your project and briefly discuss how did you integrate your part with other team member work and what issues you faced

On July 22 we all decided and finalized which part of the project should go to which person. At least two of us, included myself, did not want to do the Streaming portion of this project. But Jun easily volunteered for it, thankfully. There was no conflict in this decision. Through our group chat, we helped each other through any issues and it all went smooth. 

## challenges

Initially I tried to use this Kick starter dataset:

https://www.kaggle.com/kemical/kickstarter-projects

It was not importing correctly, I suspect due to commas in the data. So my columns had data in the wrong places. I decided to switch to the FIFA dataset. But here is the output that got produced -

https://github.com/elizabeth-nastoff/Exam_2/blob/master/screenshots/CSV_issue.png

Once I switched Datasets, the only dilemma I ran into is all the Null cells in the FIFA CSV. 

## References 

https://spark.apache.org/docs/2.4.0/api/scala/index.html#org.apache.spark.sql.Dataset

http://allaboutscala.com/big-data/spark/

https://spark.apache.org/docs/2.2.0/sql-programming-guide.html

https://mapr.com/blog/using-apache-spark-dataframes-processing-tabular-data/

https://docs.microsoft.com/en-us/azure/databricks/spark/latest/dataframes-datasets/introduction-to-dataframes-scala

https://docs.databricks.com/spark/latest/dataframes-datasets/introduction-to-dataframes-scala.html
