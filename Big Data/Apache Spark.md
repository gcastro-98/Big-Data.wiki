# Apache Spark

## Setup

We will be running Apache Spark with the Python API: `pySpark` (running in the browser).

To do so, we will use a jupyter notebook with this library installed through the corresponding docker container:

```jsx
docker pull jupyter/all-spark-notebook 
docker run -p 8888:8888 jupyter/all-spark-notebook
```

## Spark context

In Spark, communication occurs between a driver and executors. The driver has Spark jobs that it needs to run and these jobs are split into tasks that are submitted to the executors for completion. The results from these tasks are delivered back to the driver.[¶](http://127.0.0.1:8888/lab/tree/work/spark-basic/exercises_solved_Lab1.ipynb#In-Spark,-communication-occurs-between-a-driver-and-executors.--The-driver-has-Spark-jobs-that-it-needs-to-run-and-these-jobs-are-split-into-tasks-that-are-submitted-to-the-executors-for-completion.--The-results-from-these-tasks-are-delivered-back-to-the-driver.)

In order to use Spark and its API we will need to use a `SparkContext`. When running Spark, you start a new Spark application by creating a [SparkContext](http://spark.apache.org/docs/latest/api/python/pyspark.html#pyspark.SparkContext). When the `SparkContext` is created, it asks the master for some cores to use to do work. The master sets these cores aside just for you; they won't be used for other applications. When using Databricks Cloud or the virtual machine provisioned for this class, the `SparkContext` is created for you automatically as `sc`.

```jsx
import pyspark
# sc = pyspark.SparkContext('local[*]')
# Display the type of the Spark Context sc
# type(sc)

from pyspark import SparkConf, SparkContext

# Setting configurations for spark cluster
# Master ip, appliction name, executor memory
# There are many other options such as number of executor nodes, driver ip etc..

conf = (SparkConf()
         .setMaster("local")
         .setAppName("My app")
         .set("spark.executor.memory", "1g"))
sc = SparkContext(conf = conf)
```

## Spark RDD

> **Definition:** 

A Spark `RDD` (*Resilient Distributed Dataset*) is a fundamental data structure in Apache Spark, an open-source distributed computing system. RDDs are designed to handle and process large volumes of data in a distributed manner across a cluster of machines.

An RDD represents an immutable, fault-tolerant collection of elements that can be processed in parallel. It can be created from data stored in *Hadoop Distributed File System* (HDFS), local file systems, or other data sources. RDDs provide a way to perform distributed transformations and actions on the data. Some key characteristics and operations associated with RDDs are:

1. **Distributed**: RDDs are distributed across multiple nodes in a cluster, allowing parallel processing on the data.

2. **Immutable**: Once created, an RDD cannot be modified. However, you can apply transformations to create new RDDs.

3. **Fault-tolerant**: RDDs are fault-tolerant, meaning they can recover from failures. If a node fails, RDDs can be reconstructed using lineage information (i.e., the sequence of transformations applied to the base data).

4. **Lazy evaluation**: Transformations on RDDs are lazily evaluated. The actual computation is performed only when an action is triggered, allowing Spark to optimize the execution plan.

5. **Transformation operations**: RDDs support various transformations, such as map, filter, reduceByKey, join, etc. These operations create new RDDs based on the existing ones.

6. **Action operations**: Actions trigger the execution of computations on RDDs and return results or write data to external storage. Examples include count, collect, reduce, save, etc.
> 

<aside>
💡 **Note:** RDDs served as the primary data abstraction in Spark until the introduction of `DataFrames` and `Datasets`, which provided more optimized and structured ways to handle data. However, RDDs still remain a low-level API in Spark, offering more flexibility and control when needed.

</aside>

### Check in the page below how to use them!

[Using `RDD`s](Apache%20Spark/Using%20RDDs.md)

## Spark DataFrame

> **Definition:** 

Spark DataFrame is a distributed collection of data organized into named columns, similar to a table in a relational database or a data frame in R or Python's pandas library. It is an abstraction built on top of RDDs but provides a higher-level, more structured interface for data processing in Apache Spark.

Here are the key characteristics and differences between a Spark DataFrame and a Spark RDD:

1. Structure and schema: Unlike RDDs, DataFrames have a well-defined schema that specifies the names and types of columns. This enables Spark to optimize query execution and perform various optimizations, such as predicate pushdown and column pruning.

2. Language integration: DataFrames provide native support for programming languages like Python, Java, Scala, and R, making it easier to work with data using familiar syntax and libraries. RDDs, on the other hand, have a more generalized API that is not specific to any particular language.

3. Catalyst optimizer: DataFrames leverage the Catalyst optimizer, which applies a set of rules and optimizations to the query execution plan. This optimizer can efficiently optimize and compile the operations on DataFrames, resulting in better performance compared to RDDs.

4. DataFrame API: DataFrames offer a higher-level API that includes a rich set of built-in functions for data manipulation and analysis. These functions can be used directly on DataFrames without the need for explicit transformations and actions. The DataFrame API also provides support for SQL-like queries through the Spark SQL module.

5. Performance optimizations: DataFrames provide performance optimizations, such as columnar storage and vectorized execution, which can significantly speed up data processing. RDDs, being a lower-level abstraction, do not have these optimizations built-in.

6. Tungsten binary format: DataFrames use the Tungsten binary format for in-memory storage, which provides efficient serialization and compression of data. This format further enhances the performance of DataFrame operations.

Overall, while RDDs offer more flexibility and control, DataFrames provide a more optimized and structured approach to working with data in Spark. DataFrames are generally preferred for most data processing tasks due to their performance benefits, expressive API, and compatibility with various programming languages.
> 

### Check in the page below how to use them!

[Using `DataFrame`s](Apache%20Spark/Using%20DataFrames.md)