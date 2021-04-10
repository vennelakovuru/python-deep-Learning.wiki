**Video Link:https://youtu.be/BguuhrqbiIE**


**1.In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run**

* The input_dim given is 2000 which is missing.

* We have got three values in the target column of the dataset so the output neurons should be 3

* The activation is sigmoid in the source code but softmax works better for the Multiclass classification, so we have changed sigmoid to softmax.

[[/Images/DL_ICP3/code0.PNG|Capture]]

[[/Images/DL_ICP3/code1.PNG|Capture]]


[[/Images/DL_ICP3/Output1.PNG|Capture]]


**2.Add embedding layer to the model, did you experience any improvement?**

We have added the embedding layer and observed Loss value and Accuracy value. Accuracy value decreased from . The loss value increased from 

[[/Images/DL_ICP3/code2.PNG|Capture]]
[[/Images/DL_ICP3/code3.PNG|Capture]]
[[/Images/DL_ICP3/output4.PNG|Capture]]

Bonus:
We have plotted the loss and accuracy using history object

[[/Images/DL_ICP3/Output2.PNG|Capture]]
[[/Images/DL_ICP3/output3.PNG|Capture]]

Actual and predicted data:
[[/Images/DL_ICP3/output9.PNG|Capture]]

**Observation : Also added the embedding layer and observed Loss value and Accuracy value. We can observe from the below values that Loss is increased and accuracy is decreased**
Evaluation result on Test Data : Loss = 1.0623382329940796, accuracy = 0.5020800232887268
Evaluation result on Test Data with Embedded layer: Loss = 1.0574597120285034, accuracy = 0.4880799949169159
Actual Value: 1 Predicted Value [1]


**3.Apply the code on 20_newsgroup data set we worked in the previous classes**

We have applied the code on the News group dataset and calculated the Accuracy and Loss values.

[[/Images/DL_ICP3/code4.PNG|Capture]]

[[/Images/DL_ICP3/code5.PNG|Capture]]

[[/Images/DL_ICP3/output5.PNG|Capture]]

[[/Images/DL_ICP3/output7.PNG|Capture]]

**Bonus:**
We have plotted the loss and accuracy using history object

[[/Images/DL_ICP3/output6.PNG|Capture]]

[[/Images/DL_ICP3/output8.PNG|Capture]]

Actual and predicted data:
[[/Images/DL_ICP3/output10.PNG|Capture]]

**Observation : Also added the embedding layer and observed Loss value and Accuracy value. We can observe from the below values that Loss is increased and accuracy is decreased**

Test Data result Before : Loss = 0.10452431440353394, accuracy = 0.9696969985961914 
Test Data result After Embedded layer: Loss = 0.7763029932975769, accuracy = 0.5690235495567322

**Conclusion:**
Learned types ANNs and Recurrent Neural Network.