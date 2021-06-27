# Lesson 12 - GraphFrames in Spark

## Setting up 

I downloaded my graphframes from this link: 

https://spark-packages.org/package/graphframes/graphframes

I chose the three latest versions and saved them in spark/jar. 

Here is my build file:

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/build.png)

Here is the first part of my new scala object and it's main. Also notice the imports.

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/1.png)

## 1. Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.

I used the code spark.read.option().csv("") to initially load in both the stations and trip data csv files. 

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/2.png)

Here is the output from just that section of code:

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/3.png)
![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/4.png)

## 2 & 3. Concatenate chunks into list & convert to DataFrame and remove duplicates 

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/5.png)

## 4. Name Columns 

I didn't see any need to rename the station data DF, so here is the Trips DF renamed. Also, in this screen shot I had set Start Station and end station to src and dst. I have since changed it to be Start terminal and end terminal.

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/6.png)

## 5. Output 

Trips DF: 

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/7.png)

Stations DF:

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/8.png)

## 6. Create vertices

The vertices are from the StationsDF and edges are from TripsDF. In this screenshot you can also see the line GraphFrame(vertices, edges) used to create the Graph.

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/9.png)

## 7. Show vertices 

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/11.png)

## 8. Show edges

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/12.png)

## 9. Vertex in-Degree

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/13.png)

## 10. Vertex out-Degree 

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/14.png)

## 11. Apply motif findings 

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/15.png)

## 12. Stateful Queries

This part confused me, since the examples I saw were used on simplilar data sets. I wasn't sure what would be the best way to apply this concept to something like this. So, the way I implemented it looks pretty similar to the example given by the instructor. 

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/16.png)

## 13. Subgraph with a condition 

My subgraph consists of all the data where the customer was a subscriber and in San Jose.

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/17.png)

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/18.png)



## Issues - 

initially , I couldn't get this to work in Intellij. when i tried using ["graphframes" % "graphframes" % "0.8.0-spark3.0-s_2.12"] in my library dependencies in the build.sbt file, it crashed every time and said library was not found. 

It seemed to work just fine in my Windows Power Shell: 

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/shell_set_up.png)

Eventually I directly added the graph frames jar file. I did this by selecting File -> Project Structure -> Modules -> Dependencies -> + (add) and selected the file. Then, I would get no errors before runtime, but after I ran it, I got this error:

![](https://github.com/elizabeth-nastoff/Lesson-12/blob/master/screenshots/error.png)

However, it seems like adding in the line [resolvers += "SparkPackages" at "https://dl.bintray.com/spark-packages/maven"] to my build.sbt resolved this.


References: 

https://docs.databricks.com/_static/notebooks/graph-analysis-graphframes.html

https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html