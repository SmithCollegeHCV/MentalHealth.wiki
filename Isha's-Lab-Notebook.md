
Wednesday & Thursday, June 8&9, 2016 

I tried different unsupervised methods but mostly focused on hierichal clustering on the dsm data. Im a bit confused on how many clusters to look at but looking at 3 or 5 groups, I saw some chapters really cluster together , where as some chapters like 2, 7 overlap alot. I also tried the same thing on the corrected chapters data. 



Tuesday, June 7, 2016 

Tried to do some tree based classification through different packages on a training set of the data. Then I tried it on the whole dataset. I updated the pca and factor models as well. 

Monday, June 6, 2016 


Ji Won and I went through the dsm sheet and re-organized the onsets and duration. When we were doing this found found a few mistakes in our dataset we had prepared so we spent time fixing all the errors. I am now running the simple regression model to predict chapters on the updated dataset and also starting to make a decision tree based model on it. 


> Hi Isha! Nice work last week; the initial results are looking promising. How did you fare with trying to predict the chapters? Also, have you been able to try out any tree-based methods yet?

Thursday, June 2, 2016 

-I was working on getting the final dataset that incorporated "and"s and "or"s.


-As Ji Won was doing the cleaning in python, I went ahead and started looking at the  previous data and doing some analysis. I was trying PCA and factor analysis on the symptoms and also trying to  predict the chapter based on the symptoms.







Wednesday, June 1, 2016 


-Completed the collapsing and pivoting so that the data has codes and whether or not it falls in each of the categories


-made a method to include the "and" and"or" in the table


-brainstormed couple of ways to analyze the data once its done


-currently trying to make a final data file that has all the codes and categories even the ones with "and" and "or"





Tuesday, May 31, 2016 

I was trying to clean and collapse the revised dsm spreadsheet data in R. I spent most of the day on little things like clearing the inconsistencies , spellings that kept bringing up errors. After cleaning all the data, I reshaped it so every row has information of the code which collapsed around 1500 rows to 376. Then I was having problems pivoting the categories so there were dummy variables for each type of category. It was because the list of categories was being read as one. 
 