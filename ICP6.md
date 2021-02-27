## **KMeans Clustering and Data Analysis**

***
1.	Apply K means clustering in the data set provided below:
2.	Try feature scaling and then apply KMeans on the scaled features. Did that improve the Silhouette score? If Yes, can you justify why
3.	Apply PCA on the same dataset. Apply kMeans algorithm on the PCA result and report your observation if the silhouette score improved or not?

***

**Reading the given data set**

[[/Images/ICP6/code0.PNG|Capture]]


**Removing any null values by the mean.**

[[/Images/ICP6/code1.PNG|Capture]]


**Used the elbow method to find a good number of clusters with the KMeans algorithm**

[[/Images/ICP6/code2.PNG|Capture]]


**Elbow curve:**

[[/Images/ICP6/Output1.PNG|Capture]]


**Applying K-means to the given dataset**

[[/Images/ICP6/code3.PNG|Capture]]
**Silhouette score: 0.4652332327001562**


**Feature scaling and then applying KMeans on the scaled features.**

[[/Images/ICP6/code4.PNG|Capture]]
**Silhouette score: 0.2671460566463438**


**Applying PCA on the given dataset and applying K-means algorithm on the PCA result.**

[[/Images/ICP6/code5.PNG|Capture]]
**Silhouette score: 0.5107737697046884**

PCA plot:
[[/Images/ICP6/Output2.PNG|Capture]]


**Output:**

[[/Images/ICP6/Output.PNG|Capture]]
**We see that Silhouette score is improved after feature scaling but decreased on applying PCA**


**Conclusion:**
*******
On implementation of current icp learned about kmeans clustering, scaling features and about PCA.
