Explanation

Initially I tried to install IntelliJ on my Cloudera VM. I downloaded the Linux installation file and unpacked it. When i Typed the command "./idea.sh", it would not run and outputted a message mainly saying "GLIBC 2.14 not found". The VM runs on Centos 6, where glibc can not be updated. But there's a way to install 2.14 separately and use.[3] Which I have not tried yet.

Next I installed IntelliJ on my normal Windows 10 machine. I created a maven project with the directions here[1]. I tried this with the MapReduce WordCount source code given. Initially, I got an error saying "Error:java: release version 5 not supported". I fixed this with using these lines in the POP.xml

1.8 1.8
That made stopped the previous Java error, but then gave me more errors and warnings.

Now I'm working trying to run the program in the Eclipse IDE in my VM instead. Using the directions here[2]

References [1] https://github.com/autopear/Intellij-Hadoop/blob/master/README.md [2] https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/ [3] https://unix.stackexchange.com/questions/176489/how-to-update-glibc-to-2-14-in-centos-6-5