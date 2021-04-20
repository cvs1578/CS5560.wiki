**Description About ICP**:
This ICP is about getting more used to neural networks and how to run a network on different datasets.

**Objective**: 
Download the source code, and in the CNN portion run it with a different data set and report the following:
* accuracy of the model
* Describe the Data set
* Hyper parameters that you have used
* Any other observations

**Design and Implementation**:
So the first thing we have to do is find a data set. In the interest of saving time so I can work on the big project, I decided to look up the Keras datasets and found a similar dataset to the MNIST digits. The website for the Keras Datasets is here https://keras.io/api/datasets/ . The only thing I changed in the code was instead of import mnist I imported fashion_mnist and replaced mnist with fashion_mnist

![](https://github.com/cvs1578/CS5560/blob/main/ICP11/Screenshots/1.png?raw=true)

Since the code is dataset has the same amount of images, size, and same color scheme (grayscale), there was no extra work that needed to be done in order to run this dataset instead of the mnist:

![](https://github.com/cvs1578/CS5560/blob/main/ICP11/Screenshots/2.png?raw=true)

I did change the number of filters in order to get a better representation of the data from 8 to 10. 

![](https://github.com/cvs1578/CS5560/blob/main/ICP11/Screenshots/3.png?raw=true)

After that, I was able to compile the data and train the model. I did add more epochs in order to get a better trained network (30 to 50).

![](https://github.com/cvs1578/CS5560/blob/main/ICP11/Screenshots/4.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP11/Screenshots/5.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP11/Screenshots/6.png?raw=true)

a. The accuracy of this dataset turned out to be 93.7% after 50 epochs.
After running the model, we can use the model to identify the images. 

![](https://github.com/cvs1578/CS5560/blob/main/ICP11/Screenshots/7.png?raw=true)

b. This dataset is 60,000 28x28 grayscale images of 10 different clothing categories. It changes the clothes into different labels, 0 for tshirt, 1 for trouser, etc. The model was accurately able to predict the images into the correct categories. https://keras.io/api/datasets/fashion_mnist/

c. The only hyperparameters I changed in order to achieve a higher accuracy was the epochs and the number of filters.

d. The accuracy was pretty good considering how clothing articles are more diverse than letters. 

**Youtube Link**:
https://youtu.be/t76kdWv6wR0


**Conclusion**: The most difficult portion of this ICP for me was finding the right dataset. Due to time constraints, I did the fashion_mnist dataset, however I know that I need to be able to edit other datasets in order to work with this neural network. 