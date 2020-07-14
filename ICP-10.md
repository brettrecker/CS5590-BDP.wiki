# Part – 1

Full source code [ICP10.scala](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-10/Source%20Code/src/main/scala/untitled1/ICP10.scala).

## 1. Import the dataset and create data frames directly on import.

    val df = SQLContext.read.option("header", true).csv("survey.csv")
    df.show(5)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-10/Screenshots/importingdataset.png)

## 2. Save data to file.

    df.write.mode("overwrite").option("header","true").csv("output")

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-10/Screenshots/savedatatofile.png)

## 3. Check for Duplicate records in the dataset.

    val distinctCount = df.distinct().count()
    val recordCount = df.count()
    if (recordCount == distinctCount) {
      println("No Duplicates (Distinct Rows: "+ distinctCount +" = Totals Rows: " + recordCount + ")")
    } else {
      println("There are " + ((recordCount - distinctCount)/2) + "duplicate records")
    }

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-10/Screenshots/checkforduplicates.png)

## 4. Apply Union operation on the dataset and order the output by Country Name alphabetically.

    val treatYes = df.filter("treatment = 'Yes'")
    val treatNo = df.filter("treatment = 'No'")

    val unionSet = treatYes.union(treatNo).orderBy("Country")
    unionSet.show(100)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-10/Screenshots/union_sortbycountry.png)

## 5. Use Groupby Query based on treatment.

    df.groupBy("treatment").count().show(2)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-10/Screenshots/groupbytreatment.png)

# Part – 2

## 1. Apply the basic queries related to Joins and aggregate functions (at least 2)

    val df1 = treatNo.select("Age","Country","Gender","state","mental_health_consequence")
    val df2 = treatYes.select("Age","Country","Gender","state","mental_health_interview")
    val joindf = df1.join(df2, df1("Country") === df2("Country"), "outer")
    joindf.show(false)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-10/Screenshots/outerjoin.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-10/Screenshots/outerjoin2.png)

    val udf = df2.union(df1)
    val uniondf =udf.withColumn("Age", udf.col("Age").cast(DataTypes.IntegerType))
    uniondf.orderBy("Country").show(200)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-10/Screenshots/countbystate.png)

    uniondf.groupBy("Country").count().show()
    uniondf.groupBy("Country").mean("Age").show()

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-10/Screenshots/stateaverageage.png)

## 2. Write a query to fetch 13th Row in the dataset.

    println("13th Record ----> " + df.take(13).last)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-10/Screenshots/13th%20record.png)

# Learnings:

* Data Frame
* Spark SQL
* Importing data to Spark SQL
* Union
* Outer Join
* Group By
