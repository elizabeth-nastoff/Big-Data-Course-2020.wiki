**Description of Project**
The point of this project was to use hdfs commands on text files. This was done in a Cloudera virtual machine. There is no source code, everything was done within the Cloudera terminal. 

**List of tasks to complete**
* Use the given dataset
* Load it in hadoop hdfs
* Use the second file
* Append it to the first file
* Visualize file with Hue
* View the first and last lines of merged dataset using appropriate hdfs commands
* Create a new text file and load it into hdfs and try to append all three datasets

**Step by step description of actions**

*All screenshots are in a Word Document uploaded to the repository. They show nearly everything that happened. This description also informs which commands were typed in the terminal. 

The first steps of this project are to load two given text files in hadoop hdfs. I Downloaded to two text files and put them into one folder on my device. Because Cloudera is on a virtual machine, I had to share this folder with it. I did this by going through the VM settings "Devices -> Shared Folders -> Shared Folder Settings"  and selecting the folder I named "HadoopData". I also made a new folder in /cloudera/workspace also named "HadoopData". After this step, I then had to log into the terminal as a root user to merge my shared folder onto the new folder. Now the data can be accessed in the VM. 

With the command "hdfs dfs -mkdir /Lesson1" I made a new directory to hold the information for this project.

While still in the HadoopData file, the commands"hdfs dfs -CopyFromLocal word_list.txt /Lesson 1" and "hdfs dfs -CopyFromLocal shakespeare.txt /Lesson 1" copied the data into the Lesson1 directory. 

To append the second file (word_list) to the first (shakespeare) I used the line "hdfs dfs -appendToFile word_list.txt /Lesson1/shakespeare.txt".  Viewing "shakespeare.txt" in Hue confirmed the text files were merged successfully with words_list at the end.

This line returned a view of the first five lines of the merged text file: "hdfs dfs -cat Lesson1/shakespeare.txt/ | head -n 5". To get the Last 5 lines, use "hdfs dfs -cat /Lesson1/shakespeare.txt/ | tail -5".  Using "hdfs dfs -tail" would have displayed the last kilobyte instead of the last few lines.

A new file named "newFile" with size zero was created using "hdfs dfs -touchz /Lesson1/newFile". To merge it with the other two text files, i used "-append to file". They were still taken locally from the original "Hadoop" data file. Checking the new file on Hue shows its a merge of the two text files.

**Learnings**
This was my first time using this software so I feel like this project helped me grasp the basics of Hadoop. Doing so much in a terminal also tends to be a little unfamiliar to me, so that alone is good practice.

**Limitations**
My laptop only has 8GB of RAM, so it can have a hard time running applications like this. Since I can not allocate much memory to the VM, there's many features on Cloudera I am unable to use. It seems like Cloudera Manager is very helpful, but the VM would need at least 8GB of RAM, so my machine isn't capable of that.

**References** 
https://hadoop.apache.org/docs/r2.4.1/hadoop-project-dist/hadoop-common/FileSystemShell.html