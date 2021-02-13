**1. find the correlation between the ‘survived’ (target column) and ‘sex’ column for the Titanic usecase in class.**
 **Do you think we should keep this feature?**

* Here we have calculated the correlation between the survived and sex columns using the .corr() function. 
* Output result shows a positive correlation which says that both the quantities are dependent on each other and they change in the same direction.
* So we should keep the feature.

[[/Images/ICP4/Capture1.PNG|Capture]]


2. Implement Naïve Bayes method using scikit-learn library
Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd 
Use train_test_split to create training and testing part
Evaluate the model on test part using score and 
classification_report(y_true, y_pred)

3. Implement linear SVM method using scikit library
Use the same dataset above
Use train_test_split to create training and testing part
Evaluate the model on test part using score and 
classification_report(y_true, y_pred)
Which algorithm you got better accuracy? Can you justify why?
