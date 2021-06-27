*Description*

The goal of this project was to use the MapReduce algorithm with Hadoop on a text file to output a word count. I did this using the Eclipse IDE that came on my Cloudera VM. 

*Steps*

To set up the Java project, I followed the directions provided by my instructor, linked bellow. Most of this process involved adding the appropriate libraries. A file New Java Class file was then created, which I titled WordCount. The source code for this was provided for me. The file was then exported as a jar. 

The next step is to place the input text file in a Hadoop directory. I did this with the commands "hadoop fs -mkdir Lesson2" and "hadoop fs -put /home/cloudera/TextToCount.txt Lesson2"

MapReduce is ready to be run with the command "hadoop jar /home/cloudera/WordCount.jar WordCount Lesson2/TextToCount.txt output". Every time this is ran, it creates a new output folder. So, to run it again, delete the last output directory or create one with a new name. The word counts are now in this folder. You can locate it with "Hadoop fs -ls output" and view it with "hadoop fs -cat output/part-r-00000".

*Learnings and limitations*

The next part of the project was to only count words starting with an "A", I was unable to complete this portion at the movement. I tried many numerous ways to accomplish this but every time I ran the file, it outputted the same regular word count.

However I did enjoy this project. I don't have much experience with Java and I've never used Eclipse so that was out of my comfort zone. 

*References*

[1] https://umkc.app.box.com/s/1rrlhhoyqeeslurdpm37yxm8z62y3kg8

[2] https://github.com/chenmiao/Big_Data_Analytics_Web_Text/wiki/Hadoop-with-Cloudera-VM-(the-Word-Count-Example)

[3] https://nosqlnocry.wordpress.com/2015/03/13/hadoop-mapreduce-wordcount-example-in-java-introduction-to-hadoop-job/
