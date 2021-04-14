**Description About ICP**:

This ICP introduces us to neural networks and how hyperparameters affect the accuracy of the network.

**Objective**: 

Download code given in class and change the following hyperparameters and compare results with original model in tabular form for easy comparison:
* Change the train/test ratio and compare your findings with original train/test split (70/30). Explain why you are observing these changes (if any).
* Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.
* Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.
* Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. 
* Change the batch size and report the difference in model performance if any. 

**Design and Implementation**:
The first objective is to runt the code and get it to run. It's important to note that running this code on my old laptop caused the 'model fitting' to take over half an hour with changing the Runtime on Colab to GPU caused Colab to continuously crash. I figure this was an issue with my laptop being outdated since I've been having issues with the laptop for months now and running the code on a different computer using GPU greatly decreased the time to only a few seconds. The initial accuracy obtained was 0.914, and that will be the baseline for each of the following tests. Below are screenshots of the entire code:

![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/1.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/2.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/3.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/4.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/5.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/6.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/7.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/8.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/9.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/10.png?raw=true)



First, we'll be changing the train/test ratio. With this code, all that is needed is to change the test_size. In neural networks, it is best practice to keep your training size as high as possible because the more a network trains the more 'experience' it gets and the more accurate it is. This is easy seen with the data, obtaining 0.933 accuracy with a train/test ratio of 80/20. 

![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/11.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/12.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/13.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/14.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/D-1.png?raw=true)
