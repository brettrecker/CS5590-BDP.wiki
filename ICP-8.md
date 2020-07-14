## 1.) Spark Programming

### Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. Present your use case in map reduce paradigm as shown below (for word count).

A.) I upgraded my Java version on my local machine, downloaded and installed Scala, as well as Intellij and made sure to add the Scala plugin.  I also downloaded and installed Spark/winutils.exe which required updating environment variables on my local machine:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Screenshots/hadoop_home.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Screenshots/spark_scala_home.png)

B.) Using the provided source code (https://umkc.app.box.com/s/mq7vvxarrrw2f5z0iukc1wchyyevyqo5), I created the Scala object class WordCount:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Screenshots/SparkWordCount.scala.png)

Link to Source Code: [SparkWordCount.scala](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Source%20Code/src/main/scala/untitled1/SparkWordCount.scala)

I used lyrics to my favorite song as my input.txt:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Screenshots/SparkWordCountInput.png)

Link to [input.txt](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Source%20Code/input.txt)

Which generated the following output:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Screenshots/SparkWordCountOnput.png)

Link to [output.txt](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Source%20Code/output1/part-00001)

## 2.Secondary Sorting in Map Reduce

### Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.

A.) I created the Sorting.scala object class in Intellij:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Screenshots/Sorting.scala.png)

Link to [Sorting.scala](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Source%20Code/src/main/scala/untitled1/Sorting.scala)

B.) Below is a screenshot of my input2.txt:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Screenshots/SortingInput.png)

Link to [input2.txt](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Source%20Code/input2.txt)

C.) The following output was generated:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Screenshots/SortingOutput.png)

Links to [output1](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Source%20Code/output2/part-00000) and [output2](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-8/Source%20Code/output2/part-00001)

## 3. Learnings

* Installing Scala, IntelliJ, and Spark.
* Creating my first Scala class with Spark.
* Using Map-Reduce for Sorting.