# Graph Frames and GraphX

## 1. Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

    val trip_df = spark.read
      .format("csv")
      .option("header", "true") //reading the headers
      .load("201508_trip_data.csv")

    val station_df = spark.read
      .format("csv")
      .option("header", "true") //reading the headers
      .load("201508_station_data.csv")

    trip_df.show(10)
    station_df.show(10)

## 2. Concatenate chunks into list & convert to DataFrame.

    trip_df.select(concat(col("Start Date"), lit(","), col("End Date")).as("Trip Endpoints")).show(10, false)

## 3. Remove duplicates.

## 4. Name Columns.

## 5. Output DataFrame.

## 6. Create vertices.

## 7. Show some vertices.

## 8. Show some edges.

## 9. Vertex in-Degree.

## 10. Vertex out-Degree.

## 11. Apply the motif findings.

## 12. Apply Stateful Queries.

## 13. Subgraphs with a condition.

# Bonus Part

## 1. Vertex degree.

## 2. What are the most common destinations in the dataset from location to location?

## 3. What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.

## 4. Save graphs generated to a file.