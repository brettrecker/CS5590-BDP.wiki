# 1. Create Hive Tables and Perform Queries for Use Case based on Petrol Data.

***

### a. Create petrol table and load data.  Also shows query 1 (SELECT distributer_name, SUM(vol_OUT) FROM petrol GROUP BY distributer_name;)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/create_load_petrol_query_1.png)

### b. SELECT distributer_id, vol_OUT FROM petrol order by vol_OUT desc limit 10;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/petrol_query_2.png)

### c. SELECT distributer_id, vol_OUT FROM petrol order by vol_OUT limit 10;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/petrol_query_3.png)

### d. List all distributors who have this difference, along with the year and the difference which they have in that year.

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/petrol_query_4.png)

### e. Sort By

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/petrol_query_5_sort_by.png)

### f. Cluster By

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/petrol_query_6_cluster_by.png)

### g. Distribute By

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/petrol_query_6_distribute_by.png)

***

# 2. Create Hive Tables and Perform Queries for Use Case based on Olympics Data.

***

### a. Create Olympic table and load data:

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/create_load_olympics.png)

### b. select country, SUM (total) from olympic where sport = “Swimming” GROUP BY country;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/olympic_query_1.png)

### c. select year, SUM(total) from olympic where country = “India” GROUP BY year;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/olympic_query_2.png)

### d. select country, SUM(total) from olympic GROUP BY country;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/olympic_query_3.png)

### e. select country, SUM(gold) from olympic GROUP BY country;

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/olympic_query_4.png)

### f. Which country got medals for Shooting, year wise classification?

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/olympic_query_5_1.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/olympic_query_5_2.png)

***

# 3. Create Hive Tables and Perform Queries for Use Case based on MovieLens dataset which has 3 datasets as movies, users and ratings.

***

### a. Create 3 tables called movies, ratings and users. Load the data into tables

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/create_load_movies.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/create_load_users.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/create_load_ratings.png)

### b. List all movies with genre of movie is “Action” and “Drama”

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/movies_action_drama.png)

### c. List movie ids of all movies with rating equal to 5.

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/ratings_greater_5.png)

### d. Find top 11 average rated "Action" movies with descending order of rating.

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-4/Screenshots/movies_action_rating_5.png)