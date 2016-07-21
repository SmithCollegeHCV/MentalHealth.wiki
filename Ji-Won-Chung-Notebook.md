## 07/21/2016
* "DSM-V Reordered.py"  -- debugged & removed all unicode 
* Worked on heatmap files "HeatMap - tree variation.py" (== "HeatMap Creator, varying number of trees.ipynb" and 
"HeatMap Creator, varying number of featues.py":
* heatmap programs can now take in data from Isha's program automatically 
* Updated "Tree to JSON.ipynb" : using .strip() / taking out unnecessary info 
* Key thing to note: the "categoriesList" section might need to be updated, depending on the data 
* Key thing to note: titles may not be appropriate
* Reminder: Need to update documentation 

## 07/20/2016
* Commented "DSM-V Reordered.py" (web-scraping file) -- for some reason doesn't work in jupyter 
* Worked on "Tree to JSON" -- tried inserting Left, Right info

## 07/19/2016
* Updated "Model 2 - without prereq, duration, onset-Copy2" -- Renamed "Tree to JSON":
* Now can intake Isha's files after R automatically without converting information to text files 
* Allows user input to insert and change names
* Key thing to note: dataframe[ [ columnName ] ] -- can extract the column 
* Key thing to note: can take multiple series of columns by extracting column names using list(dataframe.columns.values)[:] and inserting in same format as above  
* Talk on dplyr and web-scraping in R @ UMASS

## 07/18/2016
* Updated "Model 2 - without prereq, duration, onset" on Jupyter Notebook:
* Now writes tree data onto json file used: 
https://github.com/pierriko/gladys/blob/master/tools/dot_to_json.py 
* Tree data no longer has "values" and "\\n" 
* Dictionary of tree nodes has "class", "criteria", "samples", "gini", and "id" 
* Key thing to note: Use JSON library to read JSON files. config = json.loads(open(jsonfilename).read()) 
* Key thing to note: json.load vs json.loads -- loads is for string data 
* Key thing to note: dictionary.pop("key", None) deletes the key and its associated values 
* Key thing to note: "config" is a dictionary -- access config.keys() to find nodes of tree
* Reminder: Need to change 'X' & 'Y' reading of "Model 2 - without prereq, duration, onset" to generalize with Isha's pivot data after R 


***
### Week 10 (07/18/2016 – 07/22/2016)
***

## 07/15/2016 
* Talked about tree data format with Artemis and Isha 

## 07/14/2016 
* Worked on VAST Challenge with Alice & Submitted 

## 07/13/2016
* Commented "Compiled" and added to github 

## 07/12/2016
* Finished "Complied" on jupyter notebook 
* Key thing to note: df.drop() allows you to delete rows based on index, argument/parameter <axis = 1> indicates that it is a column, not a row 
* Key thing to note: need to reset index using df.reset_index() for consistency 
* Key thing to note: use df.to_excel to write dataframes to excel, remember to do the following: 
    writer = pd.ExcelWriter(filename, engine='xlsxwriter')
    table.to_excel(writer, sheet_name='Sheet1')
    writer.save()
* Key thing to note: using enumerate() for for loops allows you to index the index of the forloops and the List you are looping through; but it is a forloop in a (idx, element) format 
* Key thing to note: use df.ix[] to access rows, or specific cells 
* Reminder: Need to finish commenting & user input in a while loop might be nice 
* Talk on Intro to R @UMASS

## 07/11/2016
* Started creating "Compiled" on jupyter notebook -- file that organizes all the python programs: "DSM Redundancy Eliminator.py", "160603 Remove Or.py", & "160603 Duplicate Or.py" 
* Key thing to note: in order to change indexing use : "chap_df.index +=1 " 
* Key thing to note: can access an index with .index 
* Key thing to note: numpy unique -- same as R unique 
* Key thing to note: dataframe of a list does not make one cell, makes each element in the list into a row in df
* Went to Introduction to Python / Introduction to R @UMASS

***
### Week 9 (07/11/2016 – 07/15/2016)
***

## 07/08/2016 
* sklearn decision tree -- doesn't have that many features --> look into https://pypi.python.org/pypi/DecisionTree
* To download:
pip install https://pypi.python.org/packages/a1/22/fabc080239e5ecc3ca9370c9dc417360515f03eb31f3c44c4071bcfacd3f/DecisionTree-3.4.3.tar.gz
* "max_depth" can be changed as one of the parameters of tree.export_graphviz( ) <Refer to jupyter notebook Model2 - without prereq, duration, onset> 
* Key thing to note: max_depth =/= max_features

## 07/07/2016 
* Worked on "HeatMap Creator, varying number of trees" (previously "A Name"): 
* Created some functions -- to simplify code
* Changed some variable names -- number_of_trees => ntrees
* Made a copy of "HeatMap Creator, varying number of trees" to make "HeatMap Creator, varying number of features":
* max_features of random forest -- changes depending on "topPosition" 
* Key thing to note: in order to concat dataframes on pandas ---> create a list of the dataframes to combine < ex: frames = [df1, df2] df3 = pandas.concat(frames) 
* Key thing to note: dataframe.columns = ['a', 'b', 'c'] #renames columns into 'a', 'b', 'c'  of dataframe
* Key thing to note: Assigning df1[3] = df2 means that you are creating a new column in df1 called '3' 
* Key thing to note: If a column is considered an "index" it is not "data" in your dataframe --> can fix this problem: dataframe.reset_index() 

## 07/06/2016
* Worked on "A Name" 
* Read about basic decision trees, bagging, &  forests 

> Nice work on "A Name" (agreed, we've really got to work on your naming skillz :-P); I'd love to see what the new heatmaps look like. Also, a quick gotcha: the attributes of the RandomForestClassifier all have extra underscores after them (`feature_importances_`, `estimators_,` etc.)

## 07/05/2016
* Created "A Name" in jupyter notebook (Note to self: think of better names plllleeeaaaassseee smh with your naming skills):
* "A Name" combines "Ranker" & "Model 3 - Random Forest without prereq, duration, onset"
* Key thing to note: "A Name" writes data frames direclty to excel files -- .txt files are no longer necessary 
* Key thing to note: close files after each loop 
* Key thing to note: Should make functions for "A Name" & comment better 
* Key thing to note: Changed 'number_of_forests' to 'number_of_trees'
* For next time: find the attribute of each tree -- accumulate that info to create the heat map --- don't try to rebuild the model -- just extract feature_importances_

***
### Week 8 (07/05/2016 – 07/08/2016)
***

## 07/01/2016 
* Added in "Ranker.py" -- way to get rid of unnecessary rows "Name:0, dtype:" -- no longer to delete these rows from "(Date) Random Forest Data Variable Importance.xls" manually 

## 06/30/2016 
* Created "Ranker.py":
* "Ranker.py" reads in excel sheet of "160629 Random Forest Data Variable Importance.xls" and writes a file of all the positions in a .txt file called "160630 Positions.txt"
* It then takes the dataframe from both files to create one huge dataframe that has information regarding (category, features_imporatance, position) of each tree for each forest we make 
* Creates a dictionary "posfreq_dict" : keys are category names and values are a lists that tells you how many times that category has appeared in a specific position -- position is the index of the list 
* Creates a dictionary "posrate_dict" : keys are category names and values are a list that tells you the % of the frequency in which the category appeared in a specific position (position = index of the list) over 'n' # of forests
* The program is generalizable -- we can change the program based on [nforests = 20, topPosition = 10] 
* Key thing to note: creating a zeroList -- and using the same zeroList for each value of the dictionary creates a problem when updating the dictionary -- the dictionary updates the same zeroList, hence all values equally 
* Key thing to note: Need to manually take out information/specific rows out of "160629 Random Forest Data Variable Importance.xls"  

## 06/29/2016 
* semi-fixed error problem with image -- .svg files cann create graphs 
* Created "Model 2 - without prereq, duration, onset":
* Model 2 takes "160629 List of Codes.txt" and "160629 List of Binaries.txt" created by "160627 Code List Returner.py" and "160627 Binary List Returner.py" -- but unlike the 160627 versions, these do not have prereq, duration, or onset  
* Model 2 creates a tree  "mhModel2.svg" and also returns "mhModel2.dot"
* Created "Model 3 - Random Forest without prereq, duration, onset": 
* Model 3 uses sklearn, pandas, numpy and reads in a csv of "160629 List of Codes.txt" and "160629 List of Binaries.txt" to create a "160629 Random Forest Data Variable Importance.txt"
* "160629 Random Forest Data Variable Importance.txt" is the file with all the sqrt feqture_importances_ in order
* Model 3 is generalizable: can change how many forests you want to create and which of the top "____" rankings of the feature_importances_ one needs 
* Key thing to note: cannot tell what the "values =[ ]" on the graph necessarily mean 
* Key thing to note: Needed to change numpy.array for X into boolean


## 06/28/2016 
* Tried fixing the error from 06/27/2016  
* model.eps works on terminal, but nothing else
* learned some more R on swirl()
* Key thing to note: to fit the tree, clf.fit(X,Y) --> X,Y is necessary, because clf.fit(X, Y) seems to only accept numpy.arrays 
* Model 1 returns "mhModel.eps" and "mhModel.dot" and "mhModel.svg"

## 06/27/2016 
* Some more R with swirl()
* Used sklearn on jupyter to create tree. http://scikit-learn.org/stable/modules/tree.html 
* Need to put "160627 BinarySheet.xls" into array format 
* "160627 Binary List Returner.py" & "1606027 Code List Returner.py" --> returns binaries & codes in list format in .txt 
* "160627 List of Binaries.txt" and "160627 List of Codes.txt" (need to transpose Code List - and get rid of brackets manually) 
* Problem with creating a graph in an image -- error: Image not found 
* Worked on "Model 1 - with everything" in jupyter --- creates a model of the decision tree using "160627 List of Codes.txt" and "160627 List of Binaries.txt" 

***
### Week 7 (06/27/2016 – 07/01/2016)
***

## 06/24/2016 
Some more R with swirl() package.

## 06/23/2016 
Creating a survey for clinicians to clarify certain categories on "Assessment" -- shared google form 

## 06/22/2016 
Looked over "Contested Symptoms" Artemis wrote and compiled confusing categories regarding duration. 

## 06/21/2016 
Practiced more R with "An Introduction to Statistical Learning with Applications in R" and exercises of "Introduction to Machine Learning" in DataCamp.

## 06/20/2016
Made paper wigs. 

***
### Week 6 (06/20/2016 – 06/25/2016)
***

## 06/17/2016
Just some more R with "An Introduction to Statistical Learning with Applications in R" 

## 06/16/2016
Goal for the day: 
* Help Isha clean/pivot data in R

End of the day:
* Took clinician-approved DSM categorized excel file "validated_classification.xlsx"
* Based off Isha's R code --> created "MergeAll.R"  
* "MergeAll.R" collapses all chapters, symptoms, and categories by codes of "validated_classification.xlsx" and exported it to "160616 Merged.csv"
* Convert "160616 Merged.csv" --> "160616 Merged.xls"
* Put "160616 Merged.xls" into "DSM Redundancy Eliminator.py" program to rid of redundancies in chapters and categories --> Saved as "160616 Merged Text.txt" 
* "160616 Merged Text.txt" --> "160616 Merged and Cleaned XLS.xls" or "160616 Merged and Cleaned CSV.csv") 
* Took "160616 Merged and Cleaned XLS.xls" and ran through "160603 Remove Or.py" to create "160616 DSM with Removed Or. txt" which is a text file with the rows with "or's" in the category column removed
* Took "160616 Merged and Cleaned XLS.xls" and ran through "160603 Duplicate Or.py" to create "160616 DSM with Duplicate OR.txt" which is a text file with ONLY the rows with "or's" in the category column
* Converted "DSM with Duplicate with Removed Or.txt" --> "160606 DSM with Removed Or" in csv and xls version 
* Converted "DSM with Duplicate with Duplicate Or.txt" --> "160606 DSM with Duplicate Or" in csv and xls version
* Sent Isha the  "160606 DSM with Duplicate Or" &  "160606 DSM with Removed Or" CSV files to manually merge the two without the "/" or "or's" in the category column and with the binary T/F --> "Pivot_wsymptoms.csv" 


## 06/15/2016
* Talk about crowd sourcing 
* SURF talk -- The voice 
* Made Paper Wigs 

## 06/14/2016
Meeting with other summer student researchers in Data Science at Worcester Polytechnic Institute

## 06/13/2016
Goal for the day: 
* Start Machine Learning 

End of the day: 
* Started taking pictures of hats 
* Finished Chapters 1 - 2 of  "An Introduction to Statistical Learning with Applications in R" 
* Started "Data Manipulation in R with dplyr" in DataCamp 
* Started organizing clinician-categorized "DSM" on R -- got rid of unnecessary blank rows&columns 

***
### Week 5 (06/13/2016 – 06/17/2016)
***
## 06/10/2016
Goal for the day: 
* Finish "Intro to Statistics with R: Introduction" in DataCamp
* Start "Introduction to Machine Learning" in DataCamp 
* Start reading "An Introduction to Statistical Learning with Applications in R" 

End of the day: 
*  Finished "Intro to Statistics with R: Introduction" in DataCamp
*  Started reading "An Introduction to Statistical Learning with Applications in R" 
*  Started  "Introduction to Machine Learning" in DataCamp 

***
## 06/09/2016
Goal for the day: 
* Finish "Cleaning Data in R" in DataCamp 

End of the day: 
* Finished "Cleaning Data in R" in DataCamp

***
## 06/08/2016
Goal for the day: 
* Finish "Importing Data in R" in DataCamp 

End of the day: 
* Finished "Importing Data in R" -- excel part 
* Lunch Talk by Maja Milosavljevic 
* Organized frequencies of symptoms for those chapters that matched prediction chapters in "bagged.xls" 

***
## 06/07/2016
Goal for the day: 
* Finish "Intermediate R" on DataCamp
* Help Isha 

End of the day: 
* Finished "Intermediate R" on DataCamp
* Visited the Theater 

***
## 06/06/2016
Goal for the day: 
* Finish categorizing duration & onset manually 
* Some more R?

End of the day: 
* Finished categorizing duration & onset manually (had to include prereqs)  
* Fixed some errors in the excel sheet  
* Completed Introduction to R on DataCamp 

***
### Week 4 (06/06/2016 – 06/10/2016) 
***
> Hi Ji Won - Nice work last week, this dataset is really starting to come together! Let me know how you're coming along teaching yourself R; I have some useful tutorials / labs that might help if you prefer a more hands-on approach. This week, let's see if we can finish up the AND/OR - we may need the clinicians' help on this to disambiguate!

## 06/03/2016 
Goal for the day: 
* Read more R
* Sort out "Or"s on excel manually 
* Convert .txt file --> .xls & share 

End of the day: 
* Read R -- chapter 4
* Started python program on four categories of duration 
- was able to finish collecting all the codes with duration 
- but do not have excel files with merged codes AND symptoms next to it 

Notes: Must merge an old excel file into same format as Isha's in order to start categorizing into 4 things 
***
## 06/02/2016 
Goal for the day:
* Finish python program that sorts and/or combinations on excel sheet 
* Read about machine learning/R 

End of the day: 
* Finished python program that deletes repeats in "Chapters" and "Categories" -- exports to .txt file 
* Does not deal with "/" or "Or"s -- decided to manually deal with those on excel 
* Began reading about R 
* Student Lunch Panel on applying for scholarships

Notes: assign a new variable when using .split() ex) char = char.split() 
***
## 06/01/2016 
Goal for the day: 
* Work with Isha on creating the table that indicates what categories the dx is present in 
* Find a way to categorize combinations of AND/OR

End of the day: 
* Worked with Isha on creating the table -- decided to merge with R, do T/F with R & try cleaning the data with python 
* Categorized excel sheet to fit AND/OR format 
* Figure out algorithm for python cleaning
* Lunch Panel: Perception and Context in Data Visualization

***
### Week 3 (05/31/2016 – 06/03/2016) 

***
## 05/31/2016
Goal for the day: 
* Categorize AND/OR of DSM-V

End of the day:
* Categorized AND/OR of DSM-V

***
## 05/27/2016
Goal for the day: 
* Categorize DSM-V more based on feedback on "clarification" 

End of the day: 
* Sorted out more categorized based on feedback on "clarification"
* Orange highlights indicate symptoms that are not categorized 
* Gray highlights indicate symptoms that can be excluded/not necessary 

***
## 05/26/2016
Goal for the day:
* Fill in Isha on DSM-V categories
* Re-categorize using new DSM-V

End of the day:
* Finished categorizing with new DSM-V definitions with Isha
* Filled in Isha, except for github 
* Orange highlighted areas needed for clarification or of confusion 
* Wrote list of generic orange highlighted material needed for clarification in a new sheet "clarification"

> Hi Ji Won - really excellent work last week. You made some very impressive progress on categorizing the diagnostic criteria; I know that data curation can be a bit painful, but you've set us up to be able to make some really interesting discoveries about the mechanics of this document. This week, we'll start doing some initial data mining on the primary symptoms you've classified so far to see what we can learn. We'll also plan out how we're going to tackle the AND/OR operators that exist in some of the more complex criteria. Keep up the great work!

***
## 05/25/2016
Goal for the day: 
* Finish categorizing codes from tables 
* Clarify certain categories with Morganne 
* Start learning github

End of the day: 
* Finished categorizing codes from tables 
* Clarified & defined DSM-V categories with Morganne 
* Started learning/set-up github 

***
## 05/24/2016
Goal for the day: 
* Start categorizing DSM-V excel sheet 

End of the day:
* Almost finished preliminary categorization of DSM-V
* Manual insertion of codes from tables

***
## 05/23/2016 
Goal for the day:
* Resolve issue with the DSM-V tables and codes 

End of Day: 
* De-bugged DSM-V & export to .txt file 

***
### Week 2 (05/23/2016 – 05/30/2016) 
***
## 05/20/2016
Goal for the day:
* Work on DSM-V 
  * Make python program more concise/more general
  * Create functions 
  * Try to figure out what to do with the table 

End of day:
* DSM-V program
  * Generalized; concise
  * Works for most chapters 
  * Tables must be specified 

***
## 05/19/2016
Goal for the day: 
* Look into Part II Web Scraping with Python – particularly cleaning data 
* Work on DSM-V 
  * clean-up “Schizophrenia Spectrum and Other Psychotic Disorders”
  * see if it’s applicable to other chapters 

End of day:
* Worked on DSM-V  
  * Tried applying it to other DSM chapters --- generally works, but not really 
  * Encountered problems with codes in tables 

***
## 05/18/2016
Goal for the day: 
* Summarize:
  * Rethinking the Mood and Anxiety Disorders: A Quantitative Hierarchical Model for DSM-V by David Watson, University of Iowa
  * A History of DSM-5 Significant Review Committee by D.S. Kendler, 2013 Cambridge University Press Psychological Medicine
  * Mind the Gap: The Importance of Pluralistic Discource in Computing Mental Health – R. Jordan Crouser
* Work on Web Scraping DSM-V online 
* Practice More Web Scraping with Web Scraping with Python 

End of Day: 
* Summarized & Practiced Part I of Web Scraping with Python
  * RegEx, various functions – in “Web Scraping Practice…” notes 
* Started Web Scraping DSM-V online for “Schizophrenia Spectrum and Other Psychotic Disorders” 
  * Process: 
    * Created a Skeleton “DSM-V Pattern Finder”
      * Use for reference to understand html of website 
      * Includes reoccurring patterns for headers, criteria sets, etc.
    * Created “Basic Tree of Schizophrenia Spectrum” 
      * Copy and paste reoccurring patterns to simplify the html  
  * Problems encountered:
    * IDLE requires modules to be in the same folder (ex: requests, bs4) 
    * criteria.findAll(“formatting”) – returns an empty list 
      * example: “ol”, “ul” 
      * fix by: criteria.findAll(“ol”).findAll(“li”) 
    * problem finding codes when codes are inside table 
    * problems when codes appear more than once 
    * problems when "ol" does not exist – <unstructured bullet points>
    * repetition 
  * Reminders: 
    * findAll returns a set - <ResultSet> 
      * must go through a loop of findAll object 
    * Requests>urlopenlib

***
## 05/17/2016 
Goal for the Day: 
* Start learning Web Scraping with python. Used Beautiful Soup. Beautiful Soup documentation: https://www.crummy.com/software/BeautifulSoup/bs4/doc/ .
* For Practice: Web scraped table of nobel laureates from https://en.wikipedia.org/wiki/List_of_Nobel_laureates into Year, Name, and url link. 

End of Day: 
Started learning Web Scraping with Python. Referenced Web Scraping with Python: Collecting Data from the Modern Web by Ryan Mitchell. Will focus on Web Scraping before R programming. 

***
## 05/16/2016
Goal for the Day: 
* Finish CITI Quiz  
* Read
  * Rethinking the Mood and Anxiety Disorders: A Quantitative Hierarchical Model for DSM-V by David Watson, University of Iowa
  * A History of DSM-5 Significant Review Committee by D.S. Kendler, 2013 Cambridge University Press Psychological Medicine
  * Mind the Gap: The Importance of Pluralistic Discource in Computing Mental Health – R. Jordan Crouser
* Start learning R programming

End of Day: 
CITI quiz completed. Readings completed. Started on R programming using datacamp, coursera, and http://cyclismo.org/tutorial/R/. 

***
### Week 1 (05/16/2016 – 05/20/2016) 
***
