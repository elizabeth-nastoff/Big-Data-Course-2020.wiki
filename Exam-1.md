## 1. Hadoop MapReduce Algorithm - Finding common Facebook friends

Done by Uyen Dang 

Project: 

https://github.com/jun0405/umkc_2020_big_data_team_1/tree/master/1.%20Facebook

## 2. Use case - Top 10 YouTube videos

By Gabriella Willis

Project:

https://github.com/jun0405/umkc_2020_big_data_team_1/tree/master/2.%20Youtube

## 3. Hive and Solr Use case 

### Solr - Seinfeld Dataset by Brett Recker 

Project:

https://github.com/jun0405/umkc_2020_big_data_team_1/tree/master/4.%20SOLR

### Hive - SuperHero Dataset By Elizabeth Nastoff

Project:

https://github.com/jun0405/umkc_2020_big_data_team_1/tree/master/3.%20Hive

Step 1 - Creating the hive table from the Super Hero data set:

After starting Hive, the commands "Create table" and "Load data local inpath" take care of creating a table from my csv file. I (accidentally spelled heroes wrong and never changed it)

![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Create_Table.png)

# Queries

Queries can now easily be preformed on the table I made. 

### 1. Who are smallest heroes, shown by weights under 50? Show the heroes name, gender, and weight.

At first I noticed many values for weight were -99, assuming that means weight is unknown. so I disregarded them by adding weight > 0.

hive> SELECT name, gender, weight FROM heroes WHERE ((wheight<50) and (weight > 0)) SORT BY weight;

![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q1.png)

### 2. Which heroes are androids?

hive> SELECT name, race FROM heroes WHERE race = "Android" CLUSTER BY name;

![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q2.png)

### 3. Which heroes are NOT published by Marvel or DC Comics? 

hive> SELECT name, publisher FROM heroes WHERE ((publisher != "Marvel Comics") AND (publisher != "DC Comics")) cluster by publisher;

![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q3_part1.png)
![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q3_part2.png)

### 4. Which female characters have a bad alignment?

hive> SELECT name FROM heroes WHERE ((Gender = "Female") AND (alignment = "bad")) GROUP BY name;

![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q4_part1.png)
![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q4_part2.png)

### 5. List each publisher and a count of how many heroes each publisher has.

hive> SELECT publisher, count(publisher) FROM heroes GROUP BY publisher;

![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q5_part1.png)
![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q5_part2.png)

### 6. List all which heroes have a height less than 100.

hive> select name, gender, height from heroes where ((height < 100) AND (height != -99)) sort by height;

![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q6.png)

### 7. Which races match which skin color? Count for each occurrence of a race/color pair to see what's more common. 

hive> select race, skin_color, count(*) from heroes where ((skin_color != "-") AND (race != "-")) group by race, skin_color;

![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q7_part1.png)
![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q7_part2.png)

### 8. What is the correlation between hair color and good/bad alignment? Count how many "Good" heroes there are for every hair color.

hive> select hair_color, count(*) form heroes where (alignment = "good") group by hair_color;

![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q8_part1.png)
![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q8_part2.png)

### 9. Which publishers have heroes with neutral alignments, and how many?

hive> select publisher, count(*) from heroes where (alignment = "neutral") group by publisher;

![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q9.png)

### 10. who are the largest heroes, weighing over 300? List their name, weight and height.

hive> select name, height, weight from heroes where (weight > 300) sort by weight;

![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q10_part1.png)
![](https://github.com/jun0405/umkc_2020_big_data_team_1/blob/master/3.%20Hive/Screenshots/Q10_part2.png)

# Part 4 - questions

### 1. Explain the idea of this project briefly.

My portion of the project involved loading a dataset into a Hive table, then preforming queries on it to answer questions about the data.

### 2. Explain the usage of the project in today's world.

A project like this can be used to visualize certain portions of data to draw conclusions. Hive offers an easy way to count specified occurrences in data which can provide answers to a variety of questions. 

### 3. Mention the portion of the project clearly which you have worked. 

I worked on the Hive portion of part 3 of the project. 

### 4. What challenges have you faced during the development process.

Initially, choosing a dataset was tricky. First I attempted the given "Job.csv" dataset but many cells held information that included commas. This threw off my hive table since it usually uses commas to separate data in a CSV. The easiest way I know of so solve this problem is to manipulate the data before loading into Hive, but I'm not sure if that's allowed. Also, many cells for my heroes set included "-" or "-99" to indicate there was no data. This wasn't very convenient to work around and I had to filter them out or else my queries would be full of them. 

### 5. Explain the milestones of your project and briefly discuss how did you integrate your part with other team member work and what issues you faced.

My team worked together smoothly. We picked our portions of the project with no conflict. The repository was made by a team member and we were sent invitations to push our work to it. I was offered additional help with my project but my schedule didn't permit it so much since I do most of this work late at night. However, I feel like anytime a question was asked in our group chat, it was answered and resolved. 
