**VideoLink: https://youtu.be/l6yYOf0dryE**

**UseCase: Image Classification on the handwritten digits data set**

**Task1: Plot the loss and accuracy for both training data and validation data using the history object in the source code.**

**Plots for loss and accuracy,**

[[/Images/DL_ICP2/code1.PNG|Capture]]

**Output:**

[[/Images/DL_ICP2/LossOutput.PNG|Capture]]
[[/Images/DL_ICP2/AccuracyOutput.PNG|Capture]]

**Task2: Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image.**

**Predicted the model using predict classes and displaying the 3rd image of the test data**

[[/Images/DL_ICP2/code2.PNG|Capture]]

**Output: Predicted label 0**

[[/Images/DL_ICP2/PredictedLabelOutput.PNG|Capture]]

**Task3: We had used 2 hidden layers and Relu activation. Try to change the number of hidden layers and the activation to tanh or sigmoid and see what happens.**
**Task4: Run the same code without scaling the images and check the performance?**
**Here the output is shown for both with and without scaling the data, first output represents with scaling and second output without scaling data respectively.**

Given source code with 2 dense layers of relu activation:
[[/Images/DL_ICP2/code3.PNG|Capture]]

Output With Scaling data:
[[/Images/DL_ICP2/reluActivationWith2LayersOutput.PNG|Capture]]

Output Without Scaling data:
[[/Images/DL_ICP2/relu2LayersWithoutScalingOutput.PNG|Capture]]

Increased the dense layers to 4 with the same relu activation
[[/Images/DL_ICP2/code4.PNG|Capture]]

Output With Scaling data:
[[/Images/DL_ICP2/reluActivationWith4LayersOutput.PNG|Capture]]

Output Without Scaling data:
[[/Images/DL_ICP2/relu4LayersWithoutScalingOutput.PNG|Capture]]

Increased the dense layers to 4 with tanh activation
[[/Images/DL_ICP2/code5.PNG|Capture]]

Output With Scaling data:
[[/Images/DL_ICP2/tanhActivationWith4LayersOutput.PNG|Capture]]

Output Without Scaling data:
[[/Images/DL_ICP2/tanh4LayersWithoutScalingOutput.PNG|Capture]]

Increased the dense layers to 4 with tanh activation
[[/Images/DL_ICP2/code6.PNG|Capture]]

Output With Scaling data:
[[/Images/DL_ICP2/sigmoidActivationWith4LayersOutput.PNG|Capture]]

Output Without Scaling data:
[[/Images/DL_ICP2/sigmoid4LayersWithoutScalingOutput.PNG|Capture]]

**Conclusion: **
**1. On increasing the dense layers loss is increased and accuracy is decreasing whereas with different activation there are little differences with the values.**
**2. We observe that the Loss and accuracy are better with scaling the data. **

