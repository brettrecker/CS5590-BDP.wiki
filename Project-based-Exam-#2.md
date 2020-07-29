# Spark Graphx Task

**This task was completed using the [Nashville-meetup Dataset.](https://www.kaggle.com/stkbailey/nashville-meetup)**

### a. Perform Page Rank

**Link to [source code.](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Source%20Code/src/main/scala/projectexam2.scala)**

Before the Page Rank algorithm can be run, the vertices and edges dataset needed to be determined:

**Edges: [Group Edges](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Source%20Code/group-edges.csv)**

**Vertices: [Meta Groups](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Source%20Code/meta-groups.csv)**

Once this was determined, I set up the Spark project in Scala:

    object projectexam2 {

    def main(args: Array[String]) {
        System.setProperty("hadoop.home.dir", "C:\\winutils")
        val conf = new SparkConf().setMaster("local").setAppName("projectexam2")
        val sc = new SparkContext(conf)
        val spark = SparkSession
        .builder()
        .appName("Project Exam 2-4 - Spark Graphx Task")
        .config(conf = conf)
        .getOrCreate()

        Logger.getLogger("org").setLevel(Level.ERROR)
        Logger.getLogger("akka").setLevel(Level.ERROR)

Next, the dataset csv files we loaded directly into a dataframe:

    //Load group-edges.csv to edges_df data frame
    val edges_df = spark.read
      .format("csv")
      .option("header","true") //reading the headers
      .load("group-edges.csv")
      .toDF()

    println("===== Show Edges Schema =====")
    edges_df.printSchema()

    //Load meta-groups.csv to vertices_df data frame
    val vertices_df = spark.read
      .format("csv")
      .option("header","true")
      .load("meta-groups.csv")
      .toDF()

    println("===== Show Vertices Schema =====")
    vertices_df.printSchema()

Below is the schema output for both:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Screenshots/1_edge_schema.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Screenshots/2_vertices_schema.png)

The last step before setting up the Graph Frame was to rename the edges and vertices columns to include src, dst, and id:

    //rename vertices columns to include id
    val v = vertices_df
      .withColumnRenamed("group_id", "id")

    //rename edges columns to include src, dst, and rename weight
    val e = edges_df
      .withColumnRenamed("group1", "src")
      .withColumnRenamed("group2", "dst")
      .withColumnRenamed("weight", "weight2")

    //create the graph frame using the vertices and edges
    val g = GraphFrame(v, e)

Once the graph frame was set up, I displayed the vertices and edges:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Screenshots/3_vertices_data_frame.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Screenshots/4_edges_data_frame.png)

At this point, I was able to perform page rank:

    //Run PageRank until convergence to tolerance "tol"
    val PG = g.pageRank.resetProbability(0.15).tol(0.01).run()
    //Display resulting pageranks and final edge weights
    println("===== Display pageranks after running until convergence to tolerance 'tol' =====")
    PG.vertices.select("id", "pagerank").sort(desc("pagerank")).show()
    println("===== Display final edge weights after running until convergence to tolerance 'tol' =====")
    PG.edges.select("src", "dst", "weight").sort(desc("weight")).show()

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Screenshots/5_pagerank1.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Screenshots/6_weights.png)

    //Run PageRank for a fixed number of iterations (10)
    val PG2 = g.pageRank.resetProbability(0.15).maxIter(10).run()
    //Display resulting pageranks
    println("===== Display pageranks after running for a fixed number of iterations (10) =====")
    PG2.vertices.select("id", "pagerank").sort(desc("pagerank")).show()

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Screenshots/7_pagerank2.png)

    //Ran PageRank personalized for vertex "19654655"
    val PG3 = g.pageRank.resetProbability(0.15).maxIter(10).sourceId("19654655").run()
    //Display resulting pageranks
    println("===== Display pageranks after running for vertex '19654655' =====")
    PG3.vertices.select("id", "pagerank").show()

![](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Screenshots/8_pagerank3.png)

### b. State importance of using graphx on the chosen dataset

