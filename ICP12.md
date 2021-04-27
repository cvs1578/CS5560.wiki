**Description About ICP**:
This ICP is about creating an RNN to train sequential data in order to make predictions.

**Objective**: 
Using a time series data, create an RNN to train on that data and make predictions. Compare the model prediction with actual values and report on model performance

**Design and Implementation**:
First, we have to find a dataset. Using Kaggle, I was able to find and download the stock price of Apple for a few years (this is in the source). Now that we have that, we have to start importing all the libraries needed. Since it's easy to use Pandas to import csv files into datasets, I imported that. I also imported numpy because while googling the examples used numpy. Also important matplot inorder to graph, and sympy because google taught me that I need to resize the datasets for it to work. The rest of the imports were there from the example ICP given to us, and I refused to erase any of it even though most of it isn't used for this code because I had a lot of trouble with this code and don't want to keep checking which library is important and which isn't.

![](https://github.com/cvs1578/CS5560/blob/main/ICP12/Images/1.png?raw=true)

Next we import the data and verify that it's correct.

![](https://github.com/cvs1578/CS5560/blob/main/ICP12/Images/2.png?raw=true)

It's important to note that for the purposes of this ICP, we do not need most of these columns. I figured that the most important column for this dataset is the closing price, so I made another dataset filled with only the closing price.

![](https://github.com/cvs1578/CS5560/blob/main/ICP12/Images/3.png?raw=true)

Next, it's time to start getting the data ready. For training purposes, I decided to use 2900 of the data, leaving the test data only 100 because in general a bigger training size = more accurate model. Next, we had to scale the training data using MinMaxScaler in order to get the data ready for use. We then created two matrices, one (X) containing (t) data, while y contained (t+1). We then converted those two matrices into np arrays and reshaped X in order for it to get ready for the model. Declaring the model, I decided to use 3 LSTM networks with 10 nodes in each with a low dropout rate. Honestly, the reason why I did this was because the example ICP did it, and if you look at the conclusion you'll see how much issues I had with this ICP.

![](https://github.com/cvs1578/CS5560/blob/main/ICP12/Images/4.png?raw=true)

Now that the module is ready, we can now compile and fit the model. I decided to use 200 epochs (since it's a good number). Also, it's important to note that I created a Model Checkpoint but it is not needed for this code (again, afraid of removing anything after the past few days of working on it). 

![](https://github.com/cvs1578/CS5560/blob/main/ICP12/Images/5.png?raw=true)

The final epoch gave us a loss of 0.0452, which is pretty low so good. Now it's time to analyze how effective this model is with training data. First, we have to normalize the testing data first like we did with the training data, then we use model.predict in order for the model to start working. We also have to inverse both the testing data and the predict model in order for the graph to work.

![](https://github.com/cvs1578/CS5560/blob/main/ICP12/Images/6.png?raw=true)

The results are close shape wise, however there is a big difference in the actual values as the closing price went up. It was, however, still able to predict the general shape of the data, so even though it was not as accurate, it was pretty precise with the shape.

**Youtube Link**: https://youtu.be/rx9t_B_Rhs8

**Conclusion**:
In my opinion, this was the hardest ICP due to the amount of steps needed to get it working. It took days just trying to get it working, with countless google searches. At one point, my graph looked like this:

![](https://github.com/cvs1578/CS5560/blob/main/ICP12/Images/graph1.png?raw=true)

Also, at one point I had losses over 2000. I honestly have no clue how I did that.

![](https://github.com/cvs1578/CS5560/blob/main/ICP12/Images/AAHH.png?raw=true)

This resulted in me continuously editing everything, and even though there are a bit of code inside this ICP that is useless, I really don't want to mess with it in fear that the code stops working again.