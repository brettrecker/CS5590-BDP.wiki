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

	// scalastyle:on println

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-14/Screenshots/1_naive_bayes.png)

### b. Decision Tree

	object DecisionTreeClassificationExample {

	  def main(args: Array[String]): Unit = {
		val conf = new SparkConf().setAppName("Samples").setMaster("local")
		val sc = new SparkContext(conf)

		// $example on$
		// Load and parse the data file.
		val data = MLUtils.loadLibSVMFile(sc, "C:\\Users\\br030614\\Documents\\untitled2\\sample_libsvm_data.txt")

		// Split the data into training and test sets (30% held out for testing)
		val splits = data.randomSplit(Array(0.7, 0.3))
		val (trainingData, testData) = (splits(0), splits(1))

		// Train a DecisionTree model.
		//  Empty categoricalFeaturesInfo indicates all features are continuous.
		val numClasses = 2
		val categoricalFeaturesInfo = Map[Int, Int]()
		val impurity = "gini"
		val maxDepth = 5
		val maxBins = 32

		val model = DecisionTree.trainClassifier(trainingData, numClasses, categoricalFeaturesInfo,
		  impurity, maxDepth, maxBins)

		// Evaluate model on test instances and compute test error
		val labelAndPreds = testData.map { point =>
		  val prediction = model.predict(point.features)
		  (point.label, prediction)
		}
		val testErr = labelAndPreds.filter(r => r._1 != r._2).count().toDouble / testData.count()
		println(s"Test Error = $testErr")
		println(s"Learned classification tree model:\n ${model.toDebugString}")

		// Save and load model
		model.save(sc, "target/tmp/myDecisionTreeClassificationModel")
		val sameModel = DecisionTreeModel.load(sc, "target/tmp/myDecisionTreeClassificationModel")
		// $example off$

		sc.stop()
	  }
	}
	// scalastyle:on println

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-14/Screenshots/2_decision_tree.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-14/Screenshots/2b_decision_tree.png)

### c. Random Forest

	object RandomForestClassificationExample {
	  def main(args: Array[String]): Unit = {

		val conf = new SparkConf().setAppName("Samples").setMaster("local")
		val sc = new SparkContext(conf)

		// $example on$
		// Load and parse the data file.
		val data = MLUtils.loadLibSVMFile(sc, "C:\\Users\\br030614\\Documents\\untitled2\\sample_libsvm_data.txt")

		// Split the data into training and test sets (30% held out for testing)
		val splits = data.randomSplit(Array(0.7, 0.3))
		val (trainingData, testData) = (splits(0), splits(1))

		// Train a RandomForest model.
		// Empty categoricalFeaturesInfo indicates all features are continuous.
		val numClasses = 2
		val categoricalFeaturesInfo = Map[Int, Int]()
		val numTrees = 3 // Use more in practice.
		val featureSubsetStrategy = "auto" // Let the algorithm choose.
		val impurity = "gini"
		val maxDepth = 4
		val maxBins = 32

		val model = RandomForest.trainClassifier(trainingData, numClasses, categoricalFeaturesInfo,
		  numTrees, featureSubsetStrategy, impurity, maxDepth, maxBins)

		// Evaluate model on test instances and compute test error
		val labelAndPreds = testData.map { point =>
		  val prediction = model.predict(point.features)
		  (point.label, prediction)
		}
		val testErr = labelAndPreds.filter(r => r._1 != r._2).count.toDouble / testData.count()
		println(s"Test Error = $testErr")
		println(s"Learned classification forest model:\n ${model.toDebugString}")

		// Save and load model
		model.save(sc, "target/tmp/myRandomForestClassificationModel")
		val sameModel = RandomForestModel.load(sc, "target/tmp/myRandomForestClassificationModel")
		// $example off$

		sc.stop()
	  }
	}
	// scalastyle:on println

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-14/Screenshots/3_random_forest.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-14/Screenshots/3b_random_forest.png)


## 2. Clustering:

### a. KMeans

object KMeansExample {

	object KMeansExample {

	  def main(args: Array[String]) {



		val conf = new SparkConf().setAppName("Samples").setMaster("local")
		val sc = new SparkContext(conf)

		// $example on$
		// Load and parse the data
		val data = sc.textFile("C:\\Users\\br030614\\Documents\\untitled2\\kmeans_data.txt")
		val parsedData = data.map(s => Vectors.dense(s.split(' ').map(_.toDouble))).cache()

		// Cluster the data into two classes using KMeans
		val numClusters = 2
		val numIterations = 20
		val clusters = KMeans.train(parsedData, numClusters, numIterations)

		// Evaluate clustering by computing Within Set Sum of Squared Errors
		val WSSSE = clusters.computeCost(parsedData)
		println(s"Within Set Sum of Squared Errors = $WSSSE")

		// Save and load model
		clusters.save(sc, "target/tmp/KMeansExample/KMeansModel")
		val sameModel = KMeansModel.load(sc, "target/tmp/KMeansExample/KMeansModel")
		// $example off$

		sc.stop()
	  }
	}
	// scalastyle:on println

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-14/Screenshots/4_k_means.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-14/Screenshots/4b_k_means.png)

## 3. Regression:

### a. Logistic Regression

	object LogisticRegressionWithLBFGSExample {

	  def main(args: Array[String]): Unit = {

		val conf = new SparkConf().setAppName("Samples").setMaster("local")
		val sc = new SparkContext(conf)

		// $example on$
		// Load and parse the data file.
		val data = MLUtils.loadLibSVMFile(sc, "C:\\Users\\br030614\\Documents\\untitled2\\sample_libsvm_data.txt")

		// Split data into training (60%) and test (40%).
		val splits = data.randomSplit(Array(0.6, 0.4), seed = 11L)
		val training = splits(0).cache()
		val test = splits(1)

		// Run training algorithm to build the model
		val model = new LogisticRegressionWithLBFGS()
		  .setNumClasses(10)
		  .run(training)

		// Compute raw scores on the test set.
		val predictionAndLabels = test.map { case LabeledPoint(label, features) =>
		  val prediction = model.predict(features)
		  (prediction, label)
		}

		// Get evaluation metrics.
		val metrics = new MulticlassMetrics(predictionAndLabels)
		val accuracy = metrics.accuracy
		println(s"Accuracy = $accuracy")

		// Save and load model
		model.save(sc, "target/tmp/scalaLogisticRegressionWithLBFGSModel")
		val sameModel = LogisticRegressionModel.load(sc,
		  "target/tmp/scalaLogisticRegressionWithLBFGSModel")
		// $example off$

		sc.stop()
	  }
	}
	// scalastyle:on println

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-14/Screenshots/5_logistic_regression.png)

![](https://github.com/brettrecker/CS5590-BDP/blob/master/ICP-14/Screenshots/5b_logistic_regression.png)

Lessons Learned:

* Machine Learning with Scala and Spark
* MLlib
* Clustering
* Classification
* Regression