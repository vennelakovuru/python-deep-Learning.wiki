**Video Link: https://youtu.be/JQqmcQYf_BM**

**1. Add more Dense layers to the existing code and check how the accuracy changes.**

Here we Loaded the dataset using pandas. Splitting the data into train and test using the train_test_split() method. Created a Sequential model by creating a classifier for sequential(). Added the hidden and output layers to the classifier. Now I have compiled the classifier to define metrics. Now we fit the data into the model using the classifier and finally evaluated the model by using summary() and evaluate().

[[/Images/DL_ICP1/code1.PNG|Capture]]

[[/Images/DL_ICP1/code2.PNG|Capture]]

**Output:**

[[/Images/DL_ICP1/Output1BeforeAddingDenseLayers.PNG|Capture]]

[[/Images/DL_ICP1/Output1AfterAddingDenseLayers.PNG|Capture]]


**2. Change the data source to Breast Cancer dataset * available in the source code folder and make required changes. Report accuracy of the model.**

We have loaded the dataset using pandas. Next, we have categorized the given data into numerical data. Splitting the data into train and test using the train_test_split() method. Created a Sequential model by creating a classifier for sequential(). Added the hidden and output layers to a classifier. Now I have compiled the classifier to define the metrics. Now we fit the data into the model using the classifier and finally evaluated the model by using summary() and evaluate()

[[/Images/DL_ICP1/code3.PNG|Capture]]

[[/Images/DL_ICP1/code4.PNG|Capture]]

**Output:**

[[/Images/DL_ICP1/Output2.PNG|Capture]]


**3. Normalize the data before feeding the data to the model and check how the normalization changes your accuracy.**
We have created a classifier for StandardScaler() to normalize the data. Created a Sequential model by creating a classifier for sequential(). Added the hidden and output layers to the classifier. Now we have compiled the classifier to define the metrics. Then we fit the data into the model using the classifier and finally evaluated the model by using summary() and evaluate()

[[/Images/DL_ICP1/code5.PNG|Capture]]

**Output:**

[[/Images/DL_ICP1/Output3.PNG|Capture]]
