# Graph Frames and GraphX Algorithms - Distributed Collection of Data

## Link to [source code.](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-13/Source%20Code/src/main/scala/untitled1/ICP13.scala)

### 1. Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created.

    val trip = spark.read
      .format("csv")
      .option("header", "true") //reading the headers
      .load("201508_trip_data.csv")
      .toDF()

    val station = spark.read
      .format("csv")
      .option("header", "true") //reading the headers
      .load("201508_station_data.csv")
      .toDF()

    trip.printSchema()
    station.printSchema()

    trip.createOrReplaceTempView("trip")
    station.createOrReplaceTempView("station")
    val nstation = spark.sql("select * from station")
    val ntrips = spark.sql("select * from trip")

    val v = nstation
      .withColumnRenamed("name","id").distinct()
    val e = ntrips
      .withColumnRenamed("Trip ID", "TripID")
      .withColumnRenamed("Duration", "Duration")
      .withColumnRenamed("Start Date", "StartDate")
      .withColumnRenamed("Start Station", "src")
      .withColumnRenamed("Start Terminal", "StartTerminal")
      .withColumnRenamed("End Date", "EndDate")
      .withColumnRenamed("End Station", "dst")
      .withColumnRenamed("End Terminal", "EndTerminal")
      .withColumnRenamed("Bike #", "BikeNumber")
      .withColumnRenamed("Subscriber Type", "SubscriberType")
      .withColumnRenamed("Zip Code", "ZipCode")

    val g = GraphFrame(v, e)

    v.cache()
    e.cache()

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-13/Screenshots/1.png)

### 2. Triangle Count.

    val stationTC = g.triangleCount.run()
    stationTC.select("id","count").show()

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-13/Screenshots/2.png)

### 3. Find Shortest Paths w.r.t. Landmarks.

    val SP = g.shortestPaths.landmarks(Seq("Townsend at 7th","Market at 4th")).run
    SP.show(false)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-13/Screenshots/3.png)

### 4. Apply Page Rank algorithm on the dataset.

    val PG = g.pageRank.resetProbability(0.15).tol(0.01).run()
    PG.vertices.select("id", "pagerank").show()
    PG.edges.select("src", "dst", "weight").show()

    val PG2 = g.pageRank.resetProbability(0.15).maxIter(10).run()
    val PG3 = g.pageRank.resetProbability(0.15).maxIter(10).sourceId("Santa Clara at Almaden").run()

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-13/Screenshots/4.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-13/Screenshots/4-2.png)

### 5. Save graphs generated to a file.

    g.vertices.write.mode("overwrite").parquet("vertices13")
    g.edges.write.mode("overwrite").parquet("edges13")

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-13/Screenshots/5.png)

### Lessons Learned:

* Further experience with **GraphFrames** and **GraphX**
* **Triangle Count** - Computes the number of triangles passing through each vertex.
* **Shortest Path** - Computes shortest paths to the given set of landmark vertices, returning a graph where each vertex attribute is a map containing the shortest-path distance to each reachable landmark.
* **Page Rank** - outputs a probability distribution used to represent the likelihood that a person randomly clicking on links will arrive at any particular page

### Resources:

https://spark.apache.org/docs/latest/api/java/org/apache/spark/graphx/lib/TriangleCount.html
https://spark.apache.org/docs/2.2.1/api/java/org/apache/spark/graphx/lib/ShortestPaths.html
http://www.openkb.info/2016/03/understanding-pagerank-algorithm-in.html
https://umkc.app.box.com/s/g3fqabmanmm5f11hlnn6chgr59wmhp8t