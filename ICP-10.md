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
First things first, with neural networks sometimes you get lucky and you get a good accuracy or you get unlucky and get a horrible accuracy. These experiments in this ICP should have multiple trials each, yet due to time constraints I was only able to run each trial once. 
The first objective is to run the code and get it to run. It's important to note that running this code on my old laptop caused the 'model fitting' to take over half an hour with changing the Runtime on Colab to GPU caused Colab to continuously crash. I figure this was an issue with my laptop being outdated since I've been having issues with the laptop for months now and running the code on a different computer using GPU greatly decreased the time to only a few seconds. The initial accuracy obtained was 0.914, and that will be the baseline for each of the following tests. Below are screenshots of the entire code:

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



Next we will change the layers. To add a layer it is as simple as "model.add(Dense(units)). Layers are a bit tricky with neural networks because layers add a bit more complexity to the network and allows it to differentiate more items, however it is possible that adding a layer could decrease the accuracy depending on if the layer added outputs relevant data. In this case, removing and adding a layer both increased the accuracy.

![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/15.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/16.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/17.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/18.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/D-2.png?raw=true)



Next is changing the dropout ratio, which is basically allowing the network to 'turn off' neurons in order to avoid overfitting with neurons that are not as relevant to the actual results. We started with 0.5, then 0.4 and 0.6. The results show that too much dropout reduces the accuracy of the data, since the neurons that were actually relevant were basically 'ignored'. 

![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/19.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/20.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/21.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/22.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/D-3.png?raw=true)



Next we shall experiment with reducing the amount of samples of negative and neutral tweets. Of course, the accuracy went down a lot because neural networks in general do a lot better with a high sample to train.

![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/23.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/24.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/D-4.png?raw=true)

Finally we will change the batch size. The batch size size is the number of samples that is put into the network to train at a single epoch/iteration. In general, and as seen in the data below, the smaller the batch size the more accurate the data since it samples more epochs. It does, however, increase the training time, however that was not an issue with this current network and with using a computer stronger than my old laptop.

![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/25.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/26.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP10/Images/D-5.png?raw=true)

**Youtube Link**: https://youtu.be/kEyczZEQQq4

**Conclusion**:

This ICP was very straight forward and was a good way of showing us how the hyperparameters work with efficiency. The biggest issue I had was the time for the code to fully operate due to my laptop, however working on this with a stronger PC greatly reduced the time (you can literally see the moment where I switched computers in the fitting models since each epoch shows how long it took). 