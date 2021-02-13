**Videolink - https://youtu.be/eEImoSxRphw**

**Correlation between the ‘survived’ (target column) and ‘sex’ column for the Titanic usecase in class.**
 **Do you think we should keep this feature?**

***

* Here we have calculated the correlation between the survived and sex columns using the .corr() function. Output result shows a positive correlation which says that both the quantities are dependent on each other. So we should keep the feature.

[[/Images/ICP4/Capture1.PNG|Capture]]

[[/Images/ICP4/Capture1op.PNG|Capture]]


**Implement Naïve Bayes method using scikit-learn library**

***
* We loaded the dataset first using the read method of pandas. Next we have split the data into Training sets and Testing sets using the train_test_split function of scikit-learn. Now we are calling the Naive Bayes classifier model and training it with the train sets using the fit method. Predictions are done using the predict method on the model. Finally, we have evaluated the model by calculating the accuracy score.

[[/Images/ICP4/Capture2.PNG|Capture]]

[[/Images/ICP4/Capture2op.PNG|Capture]]


**Linear SVM method using scikit library**

***
* Similar to the Naive Bayes program above except that import SVC instead of GaussianNB packages in the program.

[[/Images/ICP4/Capture3.PNG|Capture]]

[[/Images/ICP4/Capture3op.PNG|Capture]]


**On comparing the accuracy score, the Naive Bayes classifier has a much higher score as compared to SVM.**
**In conclusion here in this scenario NB classifier is a better algorithm for this data set.**


