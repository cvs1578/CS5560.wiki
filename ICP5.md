**Description About ICP**

This ICP introduces us to tf-idf weighting on various .txt documents and w2v words. 

**Objective**: 

1) Create 5 separate text files containing text data and perform the following Tasks:
* Find out the top 10 TF-IDF words for the above input
* Find out the top 10 TF-IDF words for the lemmatized input
* Find out the top 10 TF-IDF words for the n-gram based input.

2) Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words
* Try without NLP
* Try with Lemmatization
* Try with NGrams

**Design and Implementation**:
The first thing we have to do is install all appropriate files. Since we are doing TF_IDF on the dataset, and because we used it in the example, We are going to install and import pyspark. Since pyspark does not have lemmatization, we also have to download nltk.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/1.png?raw=true)

Next we need to start our spark session and declare our dataframe. Since I am importing multiple text files, I thought the best way to make the dataset would be to use union on all of them, however this way I was unable to make an id for them.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/2.png?raw=true)

Now that we have the dataset, we have to tokenize the data so we can do analysis on it. This is done with a simple Tokenizer transformation.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/3.png?raw=true)

I figured the easiest way to do this ICP would be to make the three different inputs(without NLP, lemmatize, and n-gram) before a main function which would do all the tasks. In order for all of the datasets to be used, they have to have the same column name for their main data. So I started with lemmatizing. Since Spark doesn't have lemmatizer, I had to collect the tokenwords into memory. After that, I iterated 3 for loops in order to access each individual word, and then I saved the lemmatization of that word back into the memory. After that I created a dataframe by just passing it in.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/4.png?raw=true)

Next is ngrams, and for this project I decided to only do a 2-gram. Since the main function that will do all the calculations uses the column "words", I was unable to just pass on the tokenized dataset. To get around it, I tokenized the dataset again, only this time setting the output column to "ngram". Then I was able to implement the ngram dataset by setting the input column to ngram and the output column to words.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/5.png?raw=true)

Next, let's make the function that will do all the tasks. You'll pass through a dataset that contains a column that is named "words", and it will automatically do tf-idf onto the dataset. The biggest thing to note here in this section of code is the number of features set to 229. I set it there precisely in order to get as accurate data as possible with these text files.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/6.png?raw=true)

With the way this code is handled, there is no easy way to get the IDF numbers since it is in a special vector, so in order to get information I decided to save all the data and also all the tokenized words onto the disk.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/7.png?raw=true)

The data gets saved as a vector that is as big as the number of features times the amount of input data (so the text file words). The reason why the features above is set to 229 is to avoid long strings of blank data which prevents this code from accurately linking together the idf values and the tokenized words. If all text files were the same size, this data would be a lot more accurate. First, we have to store the data into a list with multiple for loops. Once you get to the third loop, the data is a double matrix with the hash side increasing by 1 and the idf side showing the idf values. For this lab, we only care about the IDF values because as long as it is inserted incrementally then the data will correspond with the correct word. We do the same for the tokenized words.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/8.png?raw=true)

Next, since both the word list and the idf list are roughly the same size we merge both lists together and sort it in order to find the top 10 words and values. Then we just make another list in order to store the words. It is very important to note that this data might not be accurate due to each text file not being the same size, causing some overlap between data. This solves all of the first objective.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/9.png?raw=true)

Next, we start the word2vec in order to find the vector representation of the words and similar words based on the data. We are still using the same dataset we passed into this function, and we just make a model by passing in the words column. With that, we can easily find the synonyms and cosine similarity of each of the top 10 words by using a simple for loop. It is important to note that in the code I did show(10), however it will only show 5 because I did findSynonyms(top[i],5) and it will only find the top 5 synonyms. Just a little error but it doesn't harm anything. This is the end of the main function and solves the second objective.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/10.png?raw=true)

Now that we have the function, all we have to do is call it and insert a dataset. First, we inserted the dataset without NLP (the first dataset we made). As you can see, it outputs the top 10 TF-IDF words and also finds all of their W2V. 

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/11.png?raw=true)

Next we insert the lemmatization dataset. Compared to the other one, it does not have 'bona', instead it has on, and also it has different values for the W2V.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/12.png?raw=true)

Finally we pass in the ngram Dataset. As you can see, the words are not fully the same and the W2V also follows ngram rules. 

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/13.png?raw=true)

**Youtube Link**: https://youtu.be/Ieft53Z0pjU 

**Conclusion**:

From this ICP I learned a bit more about Spark programming and TF-IDF and W2V. I also learned that it is easy to make a function in order to obtain data from multiple types of datasets as long as they have a common theme/column. This ICP was really challenging for me due to my limited experience with Spark, and also because I was unable to find a clear way in order to output the 10 TF-IDF since the code that was given as an example did not have a clear way to read the data besides the weird vector. With that, I had to find a way to make the vector readable and also be able to get accurate enough data. 