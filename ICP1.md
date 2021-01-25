In Class Programming 1: 

This ICP was more of an introduction to Google Colab and an reintroduction to Python programming.

After receiving the code and making it work, I was assigned to do 3 analysis tasks. First, I decided to find the frequency distribution of each character. To do this, I just simply converted the text into a character list. 
![image 1](file:///C:/Users/kwond/Pictures/Screenshot%202021-01-25%20163103.png)

Next I thought that having only the vowels would be important in data analysis, so I implemented a code that went through and only copied the vowels. NOTE that this code made the data backwards, so it would probably have to change in order to get a more accurate reading. ![image 2](file:///C:/Users/kwond/Pictures/Screenshot%202021-01-25%20163537.png)

Finally, I realized (pretty late) that the noise in the data skews the data, and with this dataset it's when you change the dataset to string it adds "Empty DataFram\nColumns:[" then  it ends with ]\nIndex: []'". To erase this noise the easiest way that I determined was to only store the data that was within "[" and "]", yet I can see how this way will not work with each dataset, but it works well for this one. ![Image 3](file:///C:/Users/kwond/Pictures/Screenshot%202021-01-25%20163703.png) ![](file:///C:/Users/kwond/Pictures/Screenshot%202021-01-25%20163703.png)