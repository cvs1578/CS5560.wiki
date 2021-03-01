**Description About ICP**
This ICP introduces us to topic modeling through Latent Dirichlet Allocation (LDA)

**Objective**: 
Using the the source code, run the code multiple times changing 3 hyperparameters values. Find the coherence score, justify your choices for the values, and compare them.

**Design and Implementation**:
The code that we used was given to us in class, and the only thing that was changed was the values in the ldamodel() function. To find these hyperparameters, I used this site: https://radimrehurek.com/gensim/models/ldamodel.html For this project, the three hyperparameters I changed are:
* num_topics: The number of requested latent topics to be extracted from the training corpus
* gamma_threshold: Minimum change in the value of the gamma parameters to continue iterating
* decay: A number between (0.5, 1] to weight what percentage of the previous lambda value is forgotten when each new document is examined.

QUICK NOTE: Due to how computer learning/modelling operates, sometimes the model 'gets lucky' and generates a higher coherence score. To account for this, multiple trials for each run should be done in order to mitigate the randomness, however due to lack of time I was unable to do that.

For each run, I changed one value in order to compare the coherence score and the pyLDAvis image in order to choose the next values. I kept track of all the runs, hyperparameter values, and coherence score in the image below:

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/Data.png?raw=true)

With the base values, we had a pyLDAvis as shown below:

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/Base.png?raw=true)

As seen, we had a major overlap between topics 6 and 7, so I figured the best thing to do would be to reduce the number of topics down to 6.

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/1.png?raw=true).

By doing this, we have no more overlap, but we decreased the score a bit too much. In order to increase the coherence score, I decided to increase the gamma threshold to 0.1 in order for the data to get hopefully more accurate data by increasing the minimum score required to continue iterating. 

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/2.png?raw=true)

The coherence score got a big increase to 0.474, so I figured we should see if we could increase the gamme_threshold to 0.2 in order to increase it anymore.

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/3.png?raw=true)

The coherence score did increase, however there is now severe overlap between 3 of the topics. Next, I figured that I should increase the decay in order to see how much the previous document really effects the coherence and the overlap.

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/4.png?raw=true)

The overlap is gone, however the coherence score dipped down to 0.40289. To see if I could increase the coherence score, I decreased the decay down to 0.6.

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/5.png?raw=true)

The coherence score increased, however overlap exists again. Next, I attempted to reduce the gamma threshold in order to see if we can remove the overlap.

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/6.png?raw=true)

The coherence score increased a lot, but there still is a tiny overlap between 5 and 6. I figured I could probably reduce teh number of topics, but just to prove my original reasoning I decided to increase the number of topics to 7.

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/7.png?raw=true) 

So my original reasoning was accurate, with there being overlap around 5,6 and 7. Now knowing that, I figured if I can reduce teh number of topics to 5 it might generate the best data.

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/8.png/)

I was incorrect. It seems for this data, the sweet spot for number of topics is 6. Now knowing this, I returned the number of topics to 6 and decreased the decay to 0.5

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/9.png?raw=true) 

There is no more overlap and the coherence score is 0.46, which is still less than the 2nd run. So now, I figured I should experiment with the decay to see if a decay of 1 is actually beneficial in any way.

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/10.png?raw=true).

The answer is nope. There needs to be some percentage of the previous lambda in order for the data to get a good score and minimum overlap. Next, I tried increasing the num of topics again to 7 just to see if anything changes while keeping the gamma threshold at 0.15.

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/11.png?raw=true)

What I got was a lot of overlap. Knowing this, I tried seeing if the gamma_threshold value between .15 and .2 would generate bigger coherence data with no overlap.

![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/12.png?raw=true).

What I got was overlap between 3 values and a lower coherence score. 

For this data, it seems like the best values for my chosen hyperparameters are: 6 for num_topics in order to reduce overlap between differing areas, a gamma threshold of 0.1 in order to make the program continue refining its data until it hits the sweet spot of 0.1, and a decay of 0.5 since this data works well with previous lambda values in order to learn. 



**Youtube Link**: https://youtu.be/fn8ABlWrWa4

**Conclusion**: 
For this ICP I learned about LDA and how its hyperparameters worked. The reason why I chose the three hyperparameters was due to me thinking those would generate the biggest difference in coherence score. The biggest challenge for me for this ICP was really learning about ldamodel. 