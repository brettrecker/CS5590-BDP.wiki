# Apache Spark MLIB

Link to [source code.](https://github.com/brettrecker/CS5590-BDP/tree/master/ICP-14/Source%20Code/src/main/scala/untitled2)

## 1. Classification:

### a. Naïve Bayes

object NaiveBayesExample {

  def main(args: Array[String]): Unit = {

    System.setProperty("hadoop.home.dir", "C:\\winutils")
    val conf = new SparkConf().setAppName("NaiveBayesExample").setMaster("local")
    val sc = new SparkContext(conf)
    //val conf = new SparkConf().setAppName("Samples").setMaster("local")
    //val sc = new SparkContext(conf)

    // $example on$
    // Load and parse the data file.
    val data = MLUtils.loadLibSVMFile(sc, "C:\\Users\\br030614\\Documents\\untitled2\\sample_libsvm_data.txt")

    // Split data into training (60%) and test (40%).
    val Array(training, test) = data.randomSplit(Array(0.6, 0.4))

    val model = NaiveBayes.train(training, lambda = 1.0, modelType = "multinomial")

    val predictionAndLabel = test.map(p => (model.predict(p.features), p.label))
    val accuracy = 1.0 * predictionAndLabel.filter(x => x._1 == x._2).count() / test.count()

    // Save and load model
    model.save(sc, "target/tmp/myNaiveBayesModel")
    val sameModel = NaiveBayesModel.load(sc, "target/tmp/myNaiveBayesModel")
    // $example off$

    sc.stop()
  }
}

### b. Decision Tree
### c. Random Forest

## 2. Clustering:

### a. KMeans

## 3. Regression:

### a. Logistic Regression