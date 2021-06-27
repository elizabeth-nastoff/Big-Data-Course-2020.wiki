# Lesson 13 - Graph Frame algorithms 

## Getting Started

First I started a new Scala project, similar my ICP 12. I am using the graph frames library "0.7.0-spark2.4-s_2.11" just as before. 

Here is the build.sbt file:

![](https://github.com/elizabeth-nastoff/Lesson-13/blob/master/ICP13_Screenshots/2.png)

Here is the beginning of my file where I stated my imports and started a new Scala object, titled "Graph_algs"

![](https://github.com/elizabeth-nastoff/Lesson-13/blob/master/ICP13_Screenshots/1.png)

## 1. Creating the GraphFrame

### Import dataset as a csv file and create data frames directly on import 

Same as ICP 12, we are using the stations and trip csv files as datasets.

showing the Stations DataFrame:

![](https://github.com/elizabeth-nastoff/Lesson-13/blob/master/ICP13_Screenshots/3.png)

showing the Trip DataFrame:
![](https://github.com/elizabeth-nastoff/Lesson-13/blob/master/ICP13_Screenshots/4.png)

### Creating vertices, edges, and the GraphFrame 

The output is additionally showing the Trip data with new column names.

![](https://github.com/elizabeth-nastoff/Lesson-13/blob/master/ICP13_Screenshots/5.png)

## 2. triangle count

![](https://github.com/elizabeth-nastoff/Lesson-13/blob/master/ICP13_Screenshots/6.png)

## 3. Find Shortest Paths w.r.t. Landmarks

For this portion of the program, I believe my code is correct. But it would not load. I let it run at least 10 minutes, and nothing would finish.

![](https://github.com/elizabeth-nastoff/Lesson-13/blob/master/ICP13_Screenshots/Shortest_path.png)

## Page Rank algorithm

this portion of the program also would not finish and I let it run for even longer than the shorted path algorithm above. I believe the code is correct.

![](https://github.com/elizabeth-nastoff/Lesson-13/blob/master/ICP13_Screenshots/Page_rank.png)

## 5. save graphs generated to a file

Additional, I couldn't get this to work either. I'm unsure what the location is supposed to be.

![](https://github.com/elizabeth-nastoff/Lesson-13/blob/master/ICP13_Screenshots/Save_GF.png)

## Bonus - BFS

![](https://github.com/elizabeth-nastoff/Lesson-13/blob/master/ICP13_Screenshots/Bonus_BFS.png)

## References 

https://graphframes.github.io/graphframes/docs/_site/user-guide.html#pagerank