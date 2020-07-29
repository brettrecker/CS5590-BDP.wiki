# Spark Graphx Task

**This task was completed using the [Nashville-meetup Dataset.](https://www.kaggle.com/stkbailey/nashville-meetup)**

### a. Perform Page Rank

Link to [source code.](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Source%20Code/src/main/scala/projectexam2.scala)

Before the Page Rank algorithm can be run, the vertices and edges dataset needed to be determined:

Edges: [Group Edges](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Source%20Code/group-edges.csv)

Vertices: [Meta Groups](https://github.com/brettrecker/CS5590-BDP/blob/master/Project%202/Source%20Code/meta-groups.csv)

Once this was determined, I set up the Spark project in Scala:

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

### b. State importance of using graphx on the chosen dataset