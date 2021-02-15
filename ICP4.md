**Description About ICP**

This ICP introduces us to Spark Programming and some of the transformations and actions that can be done using Spark.

**Objective**: 

Create a Spark project and
1. Perform at least 3 transformations on the data file.
2. Perform 3 actions on the data file.

**Design and Implementation**:

First, we have to build the spark session. By using the code given to us in the assignment, I was able to set up the Spark session remotely. 

![](https://github.com/cvs1578/CS5560/blob/main/ICP4/Screenshots/1.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP4/Screenshots/2.png?raw=true)

It is important to note that in the code given to us we mounted our google drive after we loaded the data. In order to keep the data file on my drive, I moved the code that mounted the drive up one.

![](https://github.com/cvs1578/CS5560/blob/main/ICP4/Screenshots/3.png?raw=true)

Once the dataset was mounted and ready, it was time to start working on the transformations. Transformations are known as 'lazy' as the results are not computed directly. It basically creates a new dataset from a different one. The first transformation I did was filter. Filter removed all elements(rows) that did not have the requested data. For this, I filtered out all of the dataset where the Partner was not 'Yes'. I also included the full dataset above in order to view it more clearly. 

![](https://github.com/cvs1578/CS5560/blob/main/ICP4/Screenshots/4.png?raw=true)

Next I used the groupBy function in order to group together the dataset by a specific group listed in the dataset. In my opinion, the way that I did this in this ICP could also be considered a task because in order to use groupBy you have to perform a type of function on one of the other groups. For this task, I grouped the data by genders and for each gender it calculated the average monthly charges. *Quick Note, the second function (in this example, mean() ) would not work on string groups.

![](https://github.com/cvs1578/CS5560/blob/main/ICP4/Screenshots/5.png?raw=true)

The last transformation I did was dropDuplicates, which removes any duplicates in the dataset. This is very useful in computer analysis as it makes sure the data does not accidentally have any duplicates. In retrospect, I should've used a different group in order to show how dropDuplicates, however in a more practical sense dropDuplicate would be used with customerIDs in order to make sure the customer isn't analyzed twice.

![](https://github.com/cvs1578/CS5560/blob/main/ICP4/Screenshots/6.png?raw=true)

The first action I did on the datafile was count, which returns the amount of elements (rows) inside the dataset. To show how it worked, I did it on the entire dataset and also on the filtered dataset. 

![](https://github.com/cvs1578/CS5560/blob/main/ICP4/Screenshots/7.png?raw=true)

Next, I used the take(k) function. This function returns the first k elements in the dataset so it can be used without messing with the entire data file. It is also important to note that this function with this data returned a list of rows, so after it's saved in order to show the output I used a for loop.

![](https://github.com/cvs1578/CS5560/blob/main/ICP4/Screenshots/8.png?raw=true)

The last function I used was collect(), which is effectively take(all). It returns the entire dataset as a list of rows so the data can be stored inside the program's memory.
![](https://github.com/cvs1578/CS5560/blob/main/ICP4/Screenshots/9.png?raw=true)




**Youtube Link**: https://youtu.be/vGoU5iLX8jk

**Conclusion**:

From this ICP I learned the basics of Spark programming and how it is used in a dataset. For this project, I didn't really have much difficulties besides my experience with the groupBy function and trying to map the entire dataset.
