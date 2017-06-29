* ## We thank all reviewers for spending their valuable time to read this page.
* ## Some additional answers for REVIEWER 2 are also added (which were not clearly explained in our rebuttal letter before).

* ## This page contains 6 parts which can be summarized as follow:
     + **Part1:** The semantics of "BATCH" and "WINDOW" in Strider.
     + **Part2:** Supported SPARQL operators in Strider.
     + **Part3:** Details on statistics gathering and query plan generation.
     + **Part4:** A general view about stream reasoning support in Strider. Our accepted paper on VLDB demo 2017 is provided.
     + **Part5:** A supplementary scalability evaluation
     + **Part6:** Some enlarged figures.
     + **Additional Answers for REVIEWER 2: Some overhead details**.
 



## **Part 1. The meaning of **"BATCH"** and **"WINDOW"** in Strider**
* In Spark, the basic data abstraction is called RDD (Resilient Distributed Datasets), which is a distributed, fault-tolerant collection. In Spark Streaming, the streaming model is represented as a **sequence of RDD**, namely DStream (Discretised Stream). I.e., DStream = Seq[RDD]. Each RDD is assigned a timestamp interval, e.g., an input DStream, and contains data form that interval:

        DStream = {RDD1, RDD2, RDD3}, 
        timestamp_RDD1 = [t0, t1], 
        timestamp_RDD2 = [t1, t2], 
        timestamp_RDD3 = [t2, t3].

* In Strider, the **WINDOW = T_window** works as the **RANGE** keyword in C-SPARQL, it implies to return a segment of DStream for the last T_window seconds (or millisecond, etc) in the buffer, i.e. T_window = t3 -t0, meaning the system accumulates the input data stream from t0 to t3. **BATCH** defines the time interval for each RDD. If **BATCH = T_batch**, the system periodically accumulate the input data stream with a time duration of T_batch, then encapsulates all the RDDs as DStream, i.e.:

        T_batch = (t1 - t0) = (t2 - t1) = (t3 - t2)

* The following pictures are officially given by Spark Streaming web site http://spark.apache.org/docs/latest/streaming-programming-guide.html, which may help to illustrate the difference between the **BATCH of RDD** and the **WINDOW of DStream**. See https://spark.apache.org/docs/latest/streaming-programming-guide.html for more details

![](http://spark.apache.org/docs/latest/img/streaming-dstream.png)
![](http://spark.apache.org/docs/latest/img/streaming-dstream-window.png)

## **Part 2. Supported SPARQL operators in Strider**
* **Supported Query Types**:
  + SELECT, CONSTRUCT, ASK

* **Supported Ops**: 
  + PROJECTION, JOIN, OPTIONAL(LEFT-JOIN), BGP, UNION, FILTER, DISTINCT

* **Supported Exprs (in FILTER, PROJECTION, etc)**: 
  + LogicalAnd, LogicalOr, Bound, LogicalNot, Equals, NotEquals, GreaterThan, GreaterThanOrEqual, LessThan, LessThanOrEqual, NodeValue, ExprVar

* **Aggregations** (SUM, MAX, MIN, AVG, COUNT) are about to enter the final testing phase, the implementations of other operators are in progress.


## **Part 3. Details on statistics gathering and query plan generation**
### We illustrate this part with a Forwad AQP example.

 * **Setp 1: UCG creation**.
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/fig_1.png)

   + Once an input query is initialized, we parse the query and reconstruct its corresponding UCG graph. This step is done by only once per query, i.e. at query compiled time.


 * **Step 2: Collect the statistic on each triple pattern and initialize the weight of vertex in UCG**.
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/fig_2.png)

   + Since the triple patterns are located at the bottom of the query plan (algebra tree), and query evaluation is performed in a bottom-up fashion, we start the query evaluation by computing the selection of each triple pattern 
tp_i. The cardinality Card(tp_i) and the already-computed intermediate result of tp_i are cached main memory. The **cardinality**, or let's say the **statistic gathering** is obtained by the "count" action, which returns the number of rows for each triple pattern.

   + Please note that, the "count" operation is an "action" in Spark, which causes data shuffling (each worker node returns a trace of monitoring to the driver, and the driver sums them up). The "action" will **cut** the query execution pipline (or DAG in Spark) and **derives new Spark job submission**. **In summary, on starting the computation of each triple pattern, once the statistic (cardinality) is collected, we temporally stop the query execution.**


 * **Step 3: Edge weight initialization and path cover finding in UCG**.
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/fig_3_1.png)

   + Once the weight of each vertex is initialized, the weight of each edge is inferred from its two vertices. The idea to estimate the selectivity of each edge is inspired by these two papers: (1) "Scalable Join Processing on Very Large RDF Graphs" and (2) "Characteristic sets: Accurate cardinality estimation for RDF queries with multiple joins". For more details, please check our code source and our submitted paper. Once the weight of UCG vertices is initialized, we apply the Floyd-Warshall algorithm to find the possible path cover in UCG.

 * **Step 4: Query plan generation**.
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/fig_4_1.png)

After the path cover is found, we start the query plan generation by locating the **access point**. The **access point** is choosen by picking the edge with the maximum edge weight. And it is regarded as the root node of the query plan. By recursively traversing the path, we generate our query plan in a top-down manner.


 * **The reason why we distinguish Forward and Backward**.
Generally Forward and Backward use the same query plan generation strategy. The only difference is Forward uses statistics of the current window and backward uses the statistic of previous window to estimate the next window. 

    + The two main drawback for the Forward is that **(1)** the system has to **cut** the query execution pipeline, which increases the overhead for job submission and job scheduling on the master node. **This overhead can be roughly explained as**:
Spark (or other master-slave type computing framework) uses master node to submit new job and compute the optimal locality for each job (or "task"). A sequence of controlling messages will be sent to each worker node and feedback to the master node. Then the master node locally computes the optimal locality based on these feedbacks. **(2)** Since we cached intermediate results for each triple pattern, this will increase the GC pressure on master node and worker nodes. During a long time running, we observed untypical GC pauses from time to time, which sharply declines the performance. In summary, Forward uses more accurate statistics, but also increases additional overhead for query plan generation.

    + Backward does not includes the overhead for query plan generation. However, it uses previous statistics to estimate query plan for current window. 

    + Forward and Backward complement each other.

  
## **Part 4. General illustration about **Stream Reasoning support** in Strider: our accepted demo paper on VLDB demo 2017 (to appear)**
+ **"Strider: An Adaptive, Inference-enabled Distributed RDF Stream Processing Engine"**  You can download here https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/strider-adaptive-inference.pdf
  + This paper gives a more general view on Strider. It consists of the introduction on two principal features:    **Adaptive Query Processing** and **Reasoning Support**.
  + The stream reasoning (RDFS) is already supported in Strider, and it will be released soon on github.
  + The basic idea for stream reasoning in Strider is extended from our previous work **"LiteMat: a scalable, cost-efficient inference encoding scheme for large RDF graphs"**, please check this paper here https://pdfs.semanticscholar.org/05e1/193184bb7f0cb37c483f98941d63d55503dc.pdf , published on IEEE Big Data 2015.
 


## **Part 5**. **A supplementary scalability evaluation**
We added a group of scalability evaluation. Please understand that, we can only provide a rather simplistic evaluation in such a short time (besides, the deployment and tuning takes a lot of time, the given results should still have room for improvement). The involved queries are Q4, Q5, Q6, adaptive strategy is disabled, **only static optimization is considered.**   

<img src="https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/Scalability_Latency.png" width = "550">
<img src="https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/Scalability_Throughput.png" width="550">

## **Part 6**. **Enlarged figures in the paper**
* **Strider Architecture:** 
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/Strider.png)

* **Figure 5:**
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/THP2.png)

* **Figure 6:**
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/LAT2.png)

* **Figure 7(a):**
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/3.png)

* **Figure 7(b):**
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/4.png)

* **Figure 8:**
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/5.png)


## **Additional Answers for REVIEWER 2: Some overhead details**
  + **Conversion of RDD to DataFrame**: After some tuning work (e.g. we deactivated some unnecessary Spark logs)we can achieve this process to [80ms, 120ms] for 1M triples. 
  + **The stream rate monitoring overhead**: **This is almost a non-cost operation (0.02 ms - 0.07 ms)**. This is beneficed from the DIRECT APPROACH https://spark.apache.org/docs/latest/streaming-kafka-0-8-integration.html . Sine the data temporally stored in Kafka is already RDD (i.e. KafkaRDD more precisely). To get the stream rate, the system just returns the offset of the head and the tail of message queue (for the data buffered in each window).