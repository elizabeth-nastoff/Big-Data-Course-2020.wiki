## Tech used

* Windows 10
* IntelliJ IDE Edition 2020.1.2
* Scala IntelliJ Plugin Version 2.12.0
* Spark 3.0.0
* Java jdk 1.8.0
* Windows PowerShell
* Winutils.exe - Hadoop 2.7

## Installation guide
Reference #1 was my biggest help to assuring all software was installed correctly. I already had IntelliJ and when I initially downloaded it, I added the Scala plug in easily. Java JDK can be downloaded from Oracle's website and spark is aviable at the Apache Spark download page. Here I chose Spark release 3.0 Pre built for Apache Hadoop 2.7. I used the Github link at reference #2 to install the winutils.exe

Next, it's vital to assign system variables. I When to advanced system settings -> Environmental variables -> system variables -> new and  created the variables SPARK_HOME, JAVA_HOME, and HADOOP_HOME with their individual paths as values. Additionally, I in the Environment Variables window, I went to system variables -> path -> Edit -> New and added %SPARK_HOME%\bin, %HADOOP_HOME%\BIN and %JAVA_HOME%\bin.

These commands in the PowerShell all returned true, showing everything should be installed correctly. 

![](https://github.com/elizabeth-nastoff/Lesson-8/blob/master/ScreenShots/Check_Installs.png)

Here is using the command Spark-Shell to launch Spark in the PowerShell:

![](https://github.com/elizabeth-nastoff/Lesson-8/blob/master/ScreenShots/Spark_Shell.png)

# Part 1 - Word count

Launch IntelliJ and select File -> New Project -> Scala -> sbt. Assure the correct JDK is being used and I personally adjusted my Scala version to 2.12.

Next set up Library dependencies so the build.sbt file should look like this: 

![](https://github.com/elizabeth-nastoff/Lesson-8/blob/master/ScreenShots/BuildFile.png)

Now in file system of the project add the input.txt file. Next navigate to directory ->src -> main, and right click on "Scala" and select new -> Scala Class. A window comes up where I changed the type to object and named it WordCount.

-note- Creating a new Scala Class wasn't initially an option for me. I had to right click on my root folder in, select add framework support and choose Scala.

![](https://github.com/elizabeth-nastoff/Lesson-8/blob/master/ScreenShots/create_Object.png)

WordCount.scala is now created. I was provided source code which can be found in the given_source_code directory. I made some edits to it, like changing the code     System.setProperty("hadoop.home.dir","F://winutils") to the proper path. 

![](https://github.com/elizabeth-nastoff/Lesson-8/blob/master/ScreenShots/Word_count/word_count.png)

When ran, an output folder was created. I'm not certain why, but my output was split between two files.

![](https://github.com/elizabeth-nastoff/Lesson-8/blob/master/ScreenShots/Word_count/output1.png)
![](https://github.com/elizabeth-nastoff/Lesson-8/blob/master/ScreenShots/Word_count/output2.png)

# Part 2 - Secondary Sort in Map Reduce

![](https://github.com/elizabeth-nastoff/Lesson-8/blob/master/ScreenShots/Secondary_Search/diagram.png)

In the same Project, I created a new Scala object called secondary_sorting.scala. I wasn't provided source code, so referenced [2] and [3] provided some inspiration. 

I created a new text file with the data shown in the diagram above. 

![](https://github.com/elizabeth-nastoff/Lesson-8/blob/master/ScreenShots/Secondary_Search/seach_code.png)

When ran, this also gave me two files with output:

![](https://github.com/elizabeth-nastoff/Lesson-8/blob/master/ScreenShots/Secondary_Search/output1.png)
![](https://github.com/elizabeth-nastoff/Lesson-8/blob/master/ScreenShots/Secondary_Search/output2.png)



## References:

[1] https://medium.com/@ligz/installing-standalone-spark-on-windows-made-easy-with-powershell-7f7309799bc7

[2] https://github.com/steveloughran/winutils

[3] https://github.com/stdatalabs/secondarysort/blob/master/SparkSecondarySort/src/main/scala/com/stdatalabs/SparkSecondarySort/Driver.scala

[4] https://stdatalabs.com/2017/02/mapreduce-vs-spark-secondary-sor/

