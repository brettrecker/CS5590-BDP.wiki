## 1. Create a Solr Collection including our own Field Types:

**I created the seinfeld instance and collection.  This included updating the schema.xml file with my own fields:**

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Screenshots/1_creating_seinfeld_and_updating_schema.png)

[updated_schema.xml](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%201/Output/schema.xml)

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

***

## 2. Perform 10 intuitive questions in Dataset (e.g.: pattern recognition, topic discussion, most important terms, etc.).  Use your innovation to think out of box.  Implement at least 5 nested queries among the 10.

***

## 3. Record the time execution for the queries.


***
