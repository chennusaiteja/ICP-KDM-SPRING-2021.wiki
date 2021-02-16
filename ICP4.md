Creating a Spark project, to perform the data analysis on the csvfile

**Spark Transformation** is a function that produces new RDD from the existing RDDs. It takes RDD as input and produces one or more RDD as output. Each time it creates new RDD when we apply any transformation. Thus, the so input RDDs, cannot be changed since RDD are immutable in nature.

Applying transformation built an RDD lineage, with the entire parent RDDs of the final RDD(s). RDD lineage, also known as RDD operator graph or RDD dependency graph. It is a logical execution plan i.e., it is Directed Acyclic Graph (DAG) of the entire parent RDDs of RDD.

Transformations are lazy in nature i.e., they get execute when we call an action. They are not executed immediately. Two most basic type of transformations is a map(), filter().
After the transformation, the resultant RDD is always different from its parent RDD. It can be smaller (e.g. filter, count, distinct, sample), bigger (e.g. flatMap(), union(), Cartesian()) or the same size (e.g. map).

**RDD actions** are operations that return the raw values, In other words, any RDD function that returns other than RDD[T] is considered as an action in spark programming. In this tutorial, we will learn RDD actions with Scala examples.

**Screenshot of the GitHub repository**

<img src="https://user-images.githubusercontent.com/77810354/108011272-bd326300-702c-11eb-9ddd-f93fa20d1200.PNG" alt="alt text" width="700" height="350">

**Screen shots of code and Data analysis tasks with output**

**Transformation1**


A lambda function is a small anonymous function.A lambda function can take any number of arguments, but can only have one expression.The power of lambda is better shown when you use them as an anonymous function inside another function.

The truncate() method resizes the file to the given number of bytes.

<img src="https://user-images.githubusercontent.com/77810354/108012041-64fc6080-702e-11eb-8e5b-d64229f03925.PNG" alt="alt text" width="700" height="350">


**Transformation2**


A groupby operation involves some combination of splitting the object, applying a function, and combining the results. This can be used to group large amounts of data and compute operations on these groups.
<img src="https://user-images.githubusercontent.com/77810354/108012043-662d8d80-702e-11eb-94fd-edb238fce8d7.PNG" alt="alt text" width="700" height="350">

**Transformation3**


Filtering data for monthlyCharges which are less than 50 USD
<img src="https://user-images.githubusercontent.com/77810354/108012297-07b4df00-702f-11eb-9f14-fbbfac4944d0.PNG" alt="alt text" width="700" height="350">


**Transformation4**

Combining transformation task: Filtering + grouping by

<img src="https://user-images.githubusercontent.com/77810354/108012359-2d41e880-702f-11eb-8f20-1f39df8b006d.PNG" alt="alt text" width="700" height="350">



**ACTION1**

Printing five rows of InternetService
<img src="https://user-images.githubusercontent.com/77810354/108012425-5b272d00-702f-11eb-97a1-ce03f5b32da4.PNG" alt="alt text" width="700" height="350">

**ACTION2**

Printing first row of InternetService

<img src="https://user-images.githubusercontent.com/77810354/108012475-7db94600-702f-11eb-8806-abfe1ca0bea2.PNG" alt="alt text" width="700" height="350">

**ACTION 3**

get last 3 element using tail function

<img src="https://user-images.githubusercontent.com/77810354/108012518-975a8d80-702f-11eb-8aff-63385824883b.PNG" alt="alt text" width="700" height="350">

**ACTION 4**

Printing summary

<img src="https://user-images.githubusercontent.com/77810354/108012549-b0fbd500-702f-11eb-85c0-7efdbaa8114d.PNG" alt="alt text" width="700" height="350">

**Challenges that you faced**

I faced some issues while performing transformation using lamda

**Video link**

https://youtu.be/WrC2ehBsHR8