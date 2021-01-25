In Class Programming 1: 

This ICP was more of an introduction to Google Colab and an reintroduction to Python programming.

After receiving the code and making it work, I was assigned to do 3 analysis tasks. First, I decided to find the frequency distribution of each character. To do this, I just simply converted the text into a character list. 
![Screenshot 2021-01-25 163103](https://user-images.githubusercontent.com/54755613/105776600-7a4e0580-5f2e-11eb-9d84-417367ee52ae.png)

Next I thought that having only the vowels would be important in data analysis, so I implemented a code that went through and only copied the vowels. NOTE that this code made the data backwards, so it would probably have to change in order to get a more accurate reading. ![Screenshot 2021-01-25 163537](https://user-images.githubusercontent.com/54755613/105776638-8f2a9900-5f2e-11eb-9047-201dcf5f143f.png)

Finally, I realized (pretty late) that the noise in the data skews the data, and with this dataset it's when you change the dataset to string it adds "Empty DataFram\nColumns:[" then  it ends with ]\nIndex: []'". To erase this noise the easiest way that I determined was to only store the data that was within "[" and "]", yet I can see how this way will not work with each dataset, but it works well for this one. ![Screenshot 2021-01-25 163703](https://user-images.githubusercontent.com/54755613/105776678-a7021d00-5f2e-11eb-865d-1534a81c1687.png)


The biggest challenges I've faced was using Python again since it has been a few years since I last used it, so most of the time was spent making sure I wasn't using semicolons and making a for loop in the correct way. The hardest was removing the noise since the original way I wrote the code had it separate each string into characters and insert them backwards into the code, yet that was easily fixed by using append(x) (It took 2 hours for me to realize the answer was that simple).

Oh, and adding pictures to the Wiki is a pain in the butt. 

Link to Youtube: https://youtu.be/AJaaBMz-Q9o
