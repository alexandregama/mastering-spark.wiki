# Overview #

#### What is Spark? ####

Apache Spark is a distributed and highly scalable in-memory data analytics system

#### Languages to work with? ####

- Java
- Scala
- Python
- R

#### Spark and submodules ####

Apache Spark provides four main submodules:

- SQL
- MLlib
- GraphX
- Streaming

![](https://www.packtpub.com/graphics/9781783987146/graphics/B01989_01_01.jpg)

#### Spark Machine Learning ####

The Spark MLlib module offers machine learning functionality over a number of domains
This module offers functionality that includes:

- Statistics
- Classification
- Regression
- Collaborative Filtering
- Clustering
- Dimensionality Reduction
- Feature Extraction
- Frequent Pattern Mining
- Optimization

#### Spark Streaming ####

- Input and Output operations
- Transformations
- Persistence
- Check pointing

#### Spark SQL ####

- The Spark SQL module integrates with Parquet and JSON formats
- Hive use Spark as a processing engine.

#### Spark graph processing ####

- Spark to offer fast, big data in memory graph processing
- A graph is represented by a list of vertices and edges
- GraphX is able to create and manipulate graphs using the property, structural, join, aggregation, cache, and uncache operators
- Support graph processing in Spark: VertexRDD and EdgeRDD

# Cluster Design #

- We can use a distributed storage such as Hadoop
- We can use tools to move data as Kafka, Flume and Sqoop
- ZooKeeper is used to keep all configurations along the cluster
- Apache Kafka is used to work with producers, consumers and topics
- Obs: Apache Spark should not be competing with other Apache components for memory usage

