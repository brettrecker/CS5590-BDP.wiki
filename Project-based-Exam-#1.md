# USE-CASE-1.) Facebook Common Friends

### Uyen Dang

**Project Link - [Facebook Data Set](https://github.com/jun0405/umkc_2020_big_data_team_1/tree/master/1.%20Facebook)**

**Wiki Link - [Facebook Data Set](https://github.com/uyendang/CS5590---Big-Data-Programming/wiki/Project-1)**

# USE-CASE-2.) YouTube Top 10 Videos

### Gabriella Willis

**Project Link - [Youtube Data Set](https://github.com/jun0405/umkc_2020_big_data_team_1/tree/master/2.%20Youtube)**

**Wiki Link - [Youtube Data Set](https://github.com/gabriellawillis/BigData/wiki/Exam-1---Part-2:-Youtube)**

# USE-CASE-3.) Hive Superhero Data Set

### Elizabeth Nastoff

**Project Link - [Hive Superhero Data Set](https://github.com/jun0405/umkc_2020_big_data_team_1/tree/master/3.%20Hive)**

**Wiki Link - [Hive Superhero Data Set](https://github.com/elizabeth-nastoff/Exam-Project-1) ** 

# USE-CASE-4.) SOLR Seinfeld Data Set

### Brett Recker

### Technologies Used:

* VirtualBox
* Cloudera
* SORL
* Kaggle
* GitHub

### About SOLR:

* Created by Yonik Seeley for CNET
* Enterprise Search platform for Apache Lucene
* Open Source
* Highly reliable, scalable, fault tolerant
* Support distributed Indexing (SolrCloud), Replication, and load balanced querying

## 1. Create a Solr Collection including our own Field Types:

**I created the seinfeld instance and collection.  This included updating the schema.xml file with my own fields:**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/1_creating_seinfeld_and_updating_schema.png)

[updated_schema.xml](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/schema.xml)<br/>

**Field Types added:**

```<field name="id" type="int" indexed="true" stored="true" required="true" multiValued="false" />
<field name="Season" type="long" indexed="true" stored="true" />
<field name="EpisodeNo" type="float" indexed="true" stored="true" />
<field name="Title" type="text_general" indexed="true" stored="true" />
<field name="AirDate" type="text_general" indexed="true" stored="true" />
<field name="Writers" type="text_general" indexed="true" stored="true" />
<field name="Director" type="text_general" indexed="true" stored="true" />
<field name="SEID" type="text_general" indexed="true" stored="true" />
```

**Then, I imported the Seinfeld episode data to my newly created collection:**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/2_importing_data.png)

***

## 2. Perform 10 intuitive questions in Data Set (e.g.: pattern recognition, topic discussion, most important terms, etc.).  Use your innovation to think out of box.  Implement at least 5 nested queries among the 10.

**1. Season One episodes that were directed by Tom and written by Jerry:**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/q1_season_one_tom_jerry.png)

**2. Episodes with an Airdate of December 1991 (using proximity searching).**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/q2_airdate_dec_1991.png)

**3. Episodes from Season Seven that were not directed by Tom.**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/q3_season_7_not_tom.png)

**4. Fuzzy Logic Search on Title with "good" and a 75% match.**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/q4_fuzzy_title_good.png)

**5. Fuzzy Logic Search on Title with "good" and a 75% match and excluding Season One episodes.**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/q5_fuzzy_title_good_not_season_1.png)

**6. Fuzzy Logic Search on Title with a 75% match for "Jerry" OR "Seinfeld".**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/q6_fuzzy_75_jerry_seinfeld_title.png)

**7. Episodes with an AirDate of 1995 and written by Bruce.**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/q7_airdate_1995_writer_bruce.png)

**8. Episodes written by David or Jerry and Directed by Tom.**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/q8_write_david_or_jerry_director_tom.png)

**9. Episode numbers NOT between five and ten AND seasons NOT between one and five.**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/q9_episode_not_5_10_season_not_1_5.png)

**10. Episode Titles that do not include "The" and in ascending order of the title.**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/q10_title_not_the_asc_title.png)

***

## 3. Record the time execution for the queries.

**1. Season One episodes that were directed by Tom and written by Jerry:**

[query_output_1](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/q1_season_one_director_tom_jerry.txt)

**2. Episodes with an Airdate of December 1991 (using proximity searching).**

[query_output_2](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/q2_airdate_dec_1991.txt)

**3. Episodes from Season Seven that were not directed by Tom.**

[query_output_3](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/q3_season_7_not_tom.txt)

**4. Fuzzy Logic Search on Title with "good" and a 75% match.**

[query_output_4](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/q4_fuzzy_title_good.txt)

**5. Fuzzy Logic Search on Title with "good" and a 75% match and excluding Season One episodes.**

[query_output_5](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/q5_fuzzy_title_good_not_season_1.txt)

**6. Fuzzy Logic Search on Title with a 75% match for "Jerry" OR "Seinfeld".**

[query_output_6](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/q6_fuzzy_75_jerry_seinfeld_title.txt)

**7. Episodes with an AirDate of 1995 and written by Bruce.**

[query_output_7](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/q7_airdate_1995_writer_bruce.txt)

**8. Episodes written by David or Jerry and Directed by Tom.**

[query_output_8](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/q8_write_david_or_jerry_director_tom.txt)

**9. Episode numbers NOT between five and ten AND seasons NOT between one and five.**

[query_output_9](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/q9_episode_not_5_10_season_not_1_5.txt)

**10. Episode Titles that do not include "The" and in ascending order of the title.**

[query_output_10](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/q10_title_not_the_asc_title.txt)

***

## 4. Explain the following questions in the context of your final class project. (Mandatory for all students individually)

### a. Explain the idea of your project briefly.

**For this project, I used SOLR to review the Seinfeld Episodes data set.  I was interested mainly in the writers and directors of the episodes as well as the different air dates.**

### b. Explain the usage of the project in today’s World.

**This type of analysis could be used by streaming services such as Netflix to determine which episodes have already been watched by a user.  Also, this would be helpful in suggesting additional episodes to watch or other shows with the same directors/writers.**

### c. Mention the portion of the project clearly which you have worked.

**I completed the SOLR use case using the Seinfeld data Set:**

[Kaggle Seinfeld Data Set](https://www.kaggle.com/thec03u5/seinfeld-chronicles/data)

**This is described in my wiki above.**

### d. What challenges you faced during the development process.

**The main issues I faced were defined the field types to the correct data type.  Once this was completed, I was able to easily query and review the episode data.**

### Resources:

* http://lucene.apache.org/solr
* https://umkc.app.box.com/s/1jti66iilgt1xoawp4jzjvb4ks0k2p91
* https://www.kaggle.com/thec03u5/seinfeld-chronicles/data
