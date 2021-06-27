Today's ICP revolved around using Apache Solr. I began this process in my Cloudera VM terminal. Once my files and directories were created, the rest of the work was done on the Solr website. There I experimented with running different types of queries for various results. 

**Setting up**

The first step is to use the command "solrctl instancedir --generate /tmp/films". This creates a template of the instance directory. You can view this new directory and what came with it using "ls /tmp/films/conf/". Next the Schema file must be edited to fit the needs of the input. Use "gedit /tmp/films/conf/schema.xml" to open and edit. In this case, we need to add additional field names. You'll notice some more generic lables are already included in this file, such as "name" and "id". The names we need to add are genre, directed_by, type, and initial_release date". 
Here are the updates made to the Schema file:
![](https://github.com/elizabeth-nastoff/Big-Data-Course-2020/blob/main/Lesson%206/Screen%20Shots/Part1_Film/Edit%20Schem)

Now, use these two final commands in the terminal:
solrctl instancedir --create films /tmp/films
solrctl collection --create films 

From here go to Solr in the browser, click on the drop box to the left and select "films_shared1_replica1". Now select the Documents menu, change the Document Type to CSV, and copy and paste the entirety of the films.csv file in the "Document(s)" box. Shown here:
![](https://github.com/elizabeth-nastoff/Big-Data-Course-2020/blob/main/Lesson%206/Screen%20Shots/Part1_Film/AddData.png)

**Using Queries**

See reference number two for more detailed description of searching with these queries

1. Keyword matching

Simply typing "genre:Drama" in the box labeled q picked out all the films that included Drama in their genre. The fl box has "name, genra" (since I misspelled genre this time, only the names got outputted. 

![](https://github.com/elizabeth-nastoff/Big-Data-Course-2020/blob/main/Lesson%206/Screen%20Shots/Part1_Film/KeywordMatch.png)

2. Wildcard matching

Wildcard searching can be used in numerous ways. It is done with "?" for single character or "*" for multiple characters. Here I used "directed_by:*ing" to show directors with a last name ending in "ing". Notice this time I had it also output name, directed_by, and genre by using the fl box.
![](https://github.com/elizabeth-nastoff/Big-Data-Course-2020/blob/main/Lesson%206/Screen%20Shots/Part1_Film/Wildcard.png)

3. Proximity matching

For this example I used ""a love"~20" to return anything that had an "a" followed by "love" within 20 words. 

![](https://github.com/elizabeth-nastoff/Big-Data-Course-2020/blob/main/Lesson%206/Screen%20Shots/Part1_Film//Proximity.png)

4. Range searches

This restricts the output to fit in a specified range. With "initial_release_date:[2005 TO 2010]" I got all the movies that came out within those years.

![](https://github.com/elizabeth-nastoff/Big-Data-Course-2020/blob/main/Lesson%206/Screen%20Shots/Part1_Film/range.png)

5. Fuzzy logic. 

This method allows results to somewhat differ from the specified word. I used "best-2" to not only get results that included the word "best", but additionally anything that was two edits away from "best". For example, I got one result with "Fast" in it.

![](https://github.com/elizabeth-nastoff/Big-Data-Course-2020/blob/main/Lesson%206/Screen%20Shots/Part1_Film/Fuzzy_Logic.png)

**Part 2**

Part two was very similar to what was done previously. This time the data was on books. I set everything up using the same commands. For the Schema file here we had to add in series_t, sequence_i and genre_s. Notice the other names such as "inStock" and "author" were included by default. 

Once set up, I ran 5 additional queries on the data. All screenshots are located here: 

https://github.com/elizabeth-nastoff/Lesson6/tree/master/Screen%20Shots

**Limitations**

I initially had trouble figuring out how to load in the data. But once I figured out I can paste it in the Documents box, I had no troubles. Also, I was uncertain for a while about what changes needed to be made to the Schema file, but it turned out to be pretty straightforward. 


**References**

[1] http://www.solrtutorial.com/schema-xml.html

[2] https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html