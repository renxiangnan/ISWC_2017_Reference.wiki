**We lists the information for the common questions as follow**

- ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) `#1589F0`

**1** **Supported SPARQL operators in Strider**
* Supported Query Types:
  - SELECT, CONSTRUCT, ASK

* Supported Ops: 
  - PROJECTION, JOIN, OPTIONAL(LEFT-JOIN), BGP, UNION, FILTER, DISTINCT

* Supported Exprs (in FILTER, PROJECTION, etc): 
  - LogicalAnd, LogicalOr, Bound, LogicalNot, Equals, NotEquals, GreaterThan, GreaterThanOrEqual, LessThan, LessThanOrEqual, NodeValue, ExprVar

* Aggregations are about to enter the testing stage, the implementations of other operators are in progress.


**2**. **The statistics gathering for Cardinality/Selectivity estimation**

This document (a link here) mainly explains:
 * How we collect the statistic information.
 * Why we need to distinguish forward and backward, what is the difference between them, how the performance impacts come.


**3**. **The accepted demo paper on VLDB demo 2017**
+ **"Strider: An Adaptive, Inference-enabled Distributed RDF Stream Processing Engine"** 
  - This paper gives a more general view on Strider. It consists of the introductions on two principal features:    **Adaptive Query Processing** and **Reasoning Support**. You can download the paper here:
    https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/strider-adaptive-inference.pdf
  - The stream reasoning (RDFS) is already supported in Strider, we decide to release the code in our GitHub and present this part on the conference if the paper is accepted.

**4**. **Enlarged figures in the paper**
* **Strider Architecture:** 
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/Strider.png)

* **Figure 7(a):**
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/3.png)

* **Figure 7(b):**
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/4.png)

* **Figure 8:**
![](https://github.com/renxiangnan/ISWC_2017_Reference/blob/master/docs/figures/5.png)