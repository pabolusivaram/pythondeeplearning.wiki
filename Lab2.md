Lab 2 Report:

## Video Links:
For Task1,2,3:https://www.loom.com/share/5513000b5c2c4835a6fbbd1d72c8fdab
For Task 4,5,6,7:https://www.loom.com/share/833aabecb9f2496a8b00e39c69ca063f

## Team Members:
### Aditya Velugula:28

### Chakradar Chinnam:03

### Venkata Sivaram Pabolu:17

****INTRODUCTION**:**
Neural networks, a beautiful biologically-inspired programming paradigm which enables a computer to learn from observational data. Deep learning, a powerful set of techniques for learning in neural networks. Neural networks and deep learning currently provide the best solutions to many problems in image recognition, speech recognition, and natural language processing. In this report we will apply some concepts deep learning and neural network like Logistic Regression, CNN, LSTM, RNN, autoencoder etc, to solve below problems.

**OBJECTIVE:**
Our objective is to use machine learning concepts such as neural network, word embedding, autoencoders etc and will draw useful insights from data. Using above given concepts in Python and deep learning we will solve below given tasks:

Build a Sequential model using keras to implement Linear Regression with any data set of your choice except the datasets being discussed in the class or used before
a. Show the graph on TensorBoard

b. Plot the loss and then change the below parameter and report your view how the result changes in each case

learning rate
batch size
optimizer
activation function
Implement Logistic Regression on following dataset https://www.kaggle.com/ronitf/heart-disease-uci. a. Normalize the data before feeding it to the model b. Show the Loss on TensorBoard c. Change three hyperparameter and report how the accuracy changes

Implement the image classification with CNN model on anyone of the following datasets https://www.kaggle.com/slothkong/10-monkey-species https://www.kaggle.com/prasunroy/natural-images

Implement the text classification with CNN model on the following movie reviews dataset https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data.

Implement the text classification with LSTM model on the following movie reviews dataset. https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data

Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results. Tune the hyperparameters to attain good accuracy and show the results.

Apply Autoencoders on MNIST dataset and show the encoding and decoding on a particular image. Make sure you document each and every line of the code.

APPROACHES/METHODS
1. Build a Sequential model using keras to implement Linear Regression
Steps:

The dataset we took here is boston housing dataset. The Boston data frame has 506 rows and 14 columns.
We constructed a Keras sequential model.
We added two layers with activation functions 'relu'.
The optimizer we used is SGD() with learning rate 0.1
We took epochs as 50 and batch size as 64.
**Code:**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1_code1.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1_code1.png)
**Output:**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.a_output/Screenshot%20(74).png)
**TensorBoard**

![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.a_output/Screenshot%20(75).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.a_output/Screenshot%20(76).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.a_output/Screenshot%20(77).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.a_output/Screenshot%20(78).png)

**We changed learning rate from 0.1 to 0.01 and observed that loss has been increased slightly.**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/Lrchangedto0.01/Screenshot%20(79).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/Lrchangedto0.01/Screenshot%20(80).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/Lrchangedto0.01/Screenshot%20(81).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/Lrchangedto0.01/Screenshot%20(82).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/Lrchangedto0.01/Screenshot%20(83).png)
**We changed batch size from 64 to 256 and observed that loss has been increased slightly**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/batchsize/Screenshot%20(84).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/batchsize/Screenshot%20(85).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/batchsize/Screenshot%20(86).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/batchsize/Screenshot%20(87).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/batchsize/Screenshot%20(88).png)
**By changing optimizer from sgd to adam, loss has been increased.**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/ActivationfunctionusingAdam/Screenshot%20(89).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/ActivationfunctionusingAdam/Screenshot%20(90).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/ActivationfunctionusingAdam/Screenshot%20(91).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/ActivationfunctionusingAdam/Screenshot%20(92).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/ActivationfunctionusingAdam/Screenshot%20(93).png)


**Changing activation function from sigmoid to tanh increased loss**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/Activationfunctiontotanh/Screenshot%20(94).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/Activationfunctiontotanh/Screenshot%20(95).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/Activationfunctiontotanh/Screenshot%20(96).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/Activationfunctiontotanh/Screenshot%20(97).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task1.b_output/Activationfunctiontotanh/Screenshot%20(98).png)


2. Implement Logistic Regression
Steps:

We used heart dataset. This database contains 76 attributes.
We normalized the data between [0,1] before fitting it to model.
Keras sequential model is created with 3 dense layers with activation function as 'relu' and 'sigmoid'.
We used Adam optimizer and epochs 30.
**Code:**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2_code1.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2_code2.png)
**Output:**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.b_output/Screenshot%20(49).png)
**Tensorboard**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.b_output/Screenshot%20(50).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.b_output/Screenshot%20(51).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.b_output/Screenshot%20(52).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.b_output/Screenshot%20(53).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.b_output/Screenshot%20(54).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.b_output/Screenshot%20(55).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.b_output/Screenshot%20(56).png)

**Changed epoch to 20 from 50. Loss increased, accuracy decreased**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/Epochchangedfrom100to50/Screenshot%20(64).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/Epochchangedfrom100to50/Screenshot%20(65).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/Epochchangedfrom100to50/Screenshot%20(66).png)



**Optimizer function changed from Adam to SGD. Loss increased.**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/OptimizerchangedfromAdamtoSGD/Screenshot%20(69).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/OptimizerchangedfromAdamtoSGD/Screenshot%20(70).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/OptimizerchangedfromAdamtoSGD/Screenshot%20(71).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/OptimizerchangedfromAdamtoSGD/Screenshot%20(72).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/OptimizerchangedfromAdamtoSGD/Screenshot%20(73).png)


**Changed activation function from softmax to Sigmoid. Loss increased, accuracy decreased.**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/Activationchangedtosigmoid/Screenshot%20(58).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/Activationchangedtosigmoid/Screenshot%20(59).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/Activationchangedtosigmoid/Screenshot%20(60).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/Activationchangedtosigmoid/Screenshot%20(61).png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/Task2.c_output/Activationchangedtosigmoid/Screenshot%20(62).png)



3. Implement the image classification with CNN model
Steps:

Out of two dataset given we took monkey species dataset.
Dataset contains images in the training folder and validation folder.
Loaded the training dataset and the validation dataset into the pandas.
Created CNN model and used softmax activation function, batch-size: 32, optimizer: adam, epoch: 2.
**Code:**
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_3_code.png)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_3_code2.png)

**Output:**
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_3_output.png)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_3_acc.png)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_3_loss.png)






4. Implement the text classification with CNN model
Steps:

1.Loading test and train datasets and basic visualization.

2.Adding sentiment column to test dataset.

3.Preprocessing and cleaning review.

4.Seperating train and test dataset.

5.Building the model and adding the convolutional layers.

6.Fitting the model and Visualizing the loss and accuracy.

**Code:**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-4%20code.1.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-4%20code-2.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-4%20code-3.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-4%20code-4.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-4%20code-5.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-4%20code-6.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-4%20code-7.png)

   

**Output:**

  ![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-4%20output1.png)

5. Implement the text classification with LSTM model
Steps:

Clean the dataset then tokenize the sentences ,lemmatize the words and created list of unique words
padding done to equalize the lengths of all input reviews because LSTM networks needs all inputs to be same. length.
Created the model and added the LSTM hidden layers.
Created count of the number of epochs.
Visualize learning curve. Here learning curve is not ideal. It should be much smoother as it decreases. As mentioned before, altering different hyper parameters especially learning rate can have a positive impact on accuracy and learning curve.
**Code:**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-5%20code1.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-5%20code2.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-5%20code2.png)       

**Output: **
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-5%20output-1.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-5%20output-2.png)

6. Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results. Tune the hyperparameters to attain good accuracy and show the results.
Results of task4 and task5:  

Initially i have observed that CNN performs better than LSTM for this movie review dataset based on various factors like Epochs and size of dataset is small.However,LSTM is better than CNN for text classification. finally, when i have changed the epochs as same for both then LSTM performs better than CNN.

7. Apply Autoencoders on MNIST dataset and show the encoding and decoding on a particular image. Make sure you document each and every line of the code.
Steps:

1.Setting dimensions for input, encoder and decoder.

2.Using model to map input to its reconstruction.

3.Using model to map input to its encoded representation.

4.Creating the decoder layer.

5.Compiling the model and training the data set.

6.Introducing noise into the model.

7.Fitting the autoencoder model and plotting the encoding and decoding.

**Code: **  
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-7%20code-1.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-7%20code-1.png)

**Output:**
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-7%20output-1.png)
![](https://github.com/pabolusivaram/pythondeeplearning/blob/master/Lab2/sceenshots/task-7%20output-2.png)

**CONCLUSION:**
We learned how to apply deep learning concepts and algorithms to draw beautiful insights from data and predict the output. By performing all the tasks we got hands on experience on Python and deep learning concepts.