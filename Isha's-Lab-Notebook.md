**Tuesday , July 15**

- Modified the Pivoting Code in R so the Column with the Codes had both codes and Chapters. ( eg: F60_16 )


**Monday , July 15**

- Tried to help Ji Won
- Finished Intermediate Python for Data Science in DataCamp 

**Friday , July 15**

- Discussed about how to take about tree output into the format thats compatible with Artemis's program 


**Wednesday , July 13**

- Got all the Pivoting scripts up to Github
- Brainstromed with the lab for the VAST Challenge


**Tuesday , July 12**

-  Compiled all the R code of the models I had tried on the DSM data (like the trees and  and clustering etc) into clean scripts with annotations and steps
-  Attended the Data Science Workshop in UMass


**Monday , July 11**

- Made the Algorithm for the cleaning collapsing and pivoting the DSM file.
- Compiled all the R parts of the code , I had collaborated in. 

**Friday , July 8**


- From the survey results , going to ammend our data from the answers that were unanimous. In a few questions , the clinicans had different answers , not sure what to do with that,

- Going to also try factor analysis on the data




**Wednesday, Thursday , July 6&7**
Worked more on the clustering. I made a new data set by taking out the Code column and instead defined it as the label of the  rows in the data. This would only work if each code was unique so for the codes that repeated I made them slightly different (eg: F60.0a , F60.b) . Then I ran hierarchical clustering and k-means on them. I tried a few clusters and the more clusters we make the accuracy improves. I emailed Jordan some of dendograms and results. I also put up the code and plots in the google drive.

> Cool, let's catch up this afternoon (Jul. 7th) to take a look at the clustering/dendrogram results and see if we can figure out what's going on.

**Tuesday, July 5**
Tried do Hierarchical Clustering  on the data with the codes. The clusters and dendograms dont show any of the codes and I am sure if the model was working. Since the whole data is categorical , the clustering might not be going well. Going to try Two Step Cluster Analysis tomorrow.


**Friday, June 30**
Looked into the frequency of the the categories to see how many times each categories showed up. It showed that a lot of the categories show up less than 15 times in the data. Recategorized the some of the symptom categories in our pivoted data. 



**Wednesday, June 29**
Finished Into to Python fro DataScience on DataCamp.
Help Ji Won navigate and interpret the results of the model. Compared and discussed the similarities and difference in results with our previous model that predicted the Chapters. 

**Tuesday, June 28**
Showed Ji won the python package and code I found to do the tree. 
Since were building our model in Python , I  resumed learning Python.

**Monday, June 27**
Tried to find a away to merge multiple trees in R and a package that can handle more than 32 levels on a classification. Unfortunately its not compatible run on my R or the smith R server. I instead found a way to build trees in python which wouldn't have this limit.




**Friday, June 24**
Remotely worked on recreating the random forest to predict the trees.
Tried making trees on subset of groups of variables , 



**Thursday, June 23**
Added the "or" categories  in the questions and went through the symptoms to find any symptoms with withdrawl that may seem confusing to classify.
Updated all the questions and its options in a google doc for the Survey


**Wednesday , June 22**

Met with Ji won and skyped in with Artemis on making the poll questions for Clinicians
Worked on Artemis' list of symptoms and classification with discrepancies and made an initial Google form .

**Monday , June 20**

Finished making paper wigs with Kiki and Cora for the hats.
Discussed and cleared confusion with Artemis on making the polls for the clinicians.

**Friday , June 17**

I was trying correlation analysis on the new dsm merged and pivoted data. I saw that no two variables were strongly correlated with each other.

I was then trying to run PCA and Multiple corresponding analysis on  the new data just to see if a group of categories are correlated or not. My Rstudio on my computer and server is having problem with plots so I not being able to see plots from these analyses.



**Thursday, June 16, 2016**

Me and Ji Won  started cleaning and pivoting the verified data. Since the clinician data had slightly different categories and structures.  My initial code wouldn't run on this new structure and since we also wanted to include specific symptom column , so I had to write new code to clean and merge the data.  I had cleaned and merged the data in R and Ji Won  cleaned the data more got rid of repeating chapters in Python. She extracted all the entries with "or"s in them and I duplicated all the entries manually. I then took the new file and pivoted them as dummies in  R.

After we spent the whole day cleaning the data , I tried Jordan's randomForest code on  the new data. The predictions were much better than before. I then deleted few columns without any data like judgement etc.


**Wednesday, June 15, 2016**

Heard the talk on crowdsourcing to cure Alzheimers (it was really cool).I was then trying to pivot the validated  data but my code wasn't working for some reason. 

In the afternoon , I headed to the theater building to make paper wigs with Kiki. We made scalps for the paper wigs and learned how to make the paper into structures like hair. I learned a lot about the fashion in 1920s and 1960s. It was really interesting.


**Tuesday, June 14, 2016** 

Trip to WPI



**Monday, June 13, 2016 


As we were waiting for clinicians to  recheck and fix the data, I took pictures of the hats for our 3d model. I also spent the day playing with the agisoft software and learning how it works. 



Friday, June 10, 2016 

Just started python at home.




Wednesday & Thursday, June 8&9, 2016 

I tried different unsupervised methods but mostly focused on hierarchal clustering on the dsm data. I'm a bit confused on how many clusters to look at but looking at 3 or 5 groups, I saw some chapters really cluster together , where as some chapters like 2, 7 overlap alot. I also tried the same thing on the corrected chapters data. 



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
 