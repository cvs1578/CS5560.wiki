**Description About ICP**
This ICP introduces us to topic modeling through Latent Dirichlet Allocation (LDA)

**Objective**: 
Using the the source code, run the code multiple times changing 3 hyperparameters values. Find the coherence score, justify your choices for the values, and compare them.

**Design and Implementation**:
The code that we used was given to us in class, and the only thing that was changed was the values in the ldamodel() function. To find these hyperparameters, I used this site: https://radimrehurek.com/gensim/models/ldamodel.html For this project, the three hyperparameters I changed are:
* num_topics: The number of requested latent topics to be extracted from the training corpus
* gamma_threshold: Minimum change in the value of the gamma parameters to continue iterating
* decay: A number between (0.5, 1] to weight what percentage of the previous lambda value is forgotten when each new document is examined.

For each run, I changed one value in order to compare the coherence score and the pyLDAvis image in order to choose the next values. I kept track of all the runs, hyperparameter values, and coherence score in the image below:
![](https://github.com/cvs1578/CS5560/blob/main/ICP6/Screenshots/Data.png?raw=true)


**Youtube Link**:

**Conclusion**: