**Video Link:**



****Bonus question**
**1.	Plot the loss and accuracy using history object**
**2.	Predict over one sample of data and check what will be the prediction for that**


**1.In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run**

* The input_dim given is 2000 which is missing.

* There are three values in the target column of the dataset so the output neurons should be 3

* The activation function should be Softmax instead of Sigmoid as it works better for the Multiclass classification.

[[/Images/DL_ICP3/code0.PNG|Capture]]

[[/Images/DL_ICP3/code1.PNG|Capture]]

[[/Images/DL_ICP3/Output1.PNG|Capture]]


**2.Add embedding layer to the model, did you experience any improvement?**

We have added the embedding layer and observed Loss value and Accuracy value. Accuracy value decreased from . The loss value increased from 

[[/Images/DL_ICP3/code2.PNG|Capture]]
[[/Images/DL_ICP3/code3.PNG|Capture]]
[[/Images/DL_ICP3/output4.PNG|Capture]]

Bonus:
Actual and predicted data:
[[/Images/DL_ICP3/output9.PNG|Capture]]


We have plotted the loss and accuracy using history object

[[/Images/DL_ICP3/Output2.PNG|Capture]]
[[/Images/DL_ICP3/output3.PNG|Capture]]


**3.Apply the code on 20_newsgroup data set we worked in the previous classes**

We have applied the code on the News group dataset and calculated the Accuracy and Loss values.

[[/Images/DL_ICP3/code4.PNG|Capture]]
[[/Images/DL_ICP3/code5.PNG|Capture]]
[[/Images/DL_ICP3/output5.PNG|Capture]]
[[/Images/DL_ICP3/output5.PNG|Capture]]

**Bonus:**
Actual and predicted data:
[[/Images/DL_ICP3/output10.PNG|Capture]]

[[/Images/DL_ICP3/output6.PNG|Capture]]
[[/Images/DL_ICP3/output8.PNG|Capture]]

**Conclusion:**
Learned types ANNs and Recurrent Neural Network.