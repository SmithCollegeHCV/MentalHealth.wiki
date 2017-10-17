## 10/16
- [x] Added checkboxes next to categories; will be checked when all the questions belonging to that category are answered; unchecked if otherwise

Need to:
- add a submit button 
- when button is clicked, start by printing sth
- then try to make print query with button click


## After meeting
- Start by making something appear on the right side of the screen when a button is clicked 
- Not updating with every click, but make a button that would show the diagnoses until now
- A checkbox next to the categories to show the categories already answered

## How to run the interface
* Make sure mysql is installed. (https://dev.mysql.com/downloads/installer/)
1. Install flask if not installed (`pip install flask`)
2. Install flask_mysqldb if not installed (`pip install flask_mysqldb`)
3. Navigate into the directory with the FlaskApp folder (`cd ...`)
4. Run the main file MentalHealth.py by typing `python MentalHealth.py` on Terminal
5. Once the Terminal says "Running on http://127.0.0.1:5000/," go to a browser (Chrome) and type in "localhost:5000/interface"

## Features that still need to be updated
- [ ] Narrowed down diagnoses
- [ ] Diagnoses that gets updated as we answer any questions
- [ ] Calculating the percentage (or how much the checked symptoms overlap with the real symptoms of the diagnosis)
- [ ] How to show multiple possible diagnoses (scroll/arrow)

## Remaining questions
- If we are using both symptoms and evidences, what to do with number of evidence required and qualifiers?
- How to exactly update by the answered questions
- Where to begin with the visualization part of the interface
 
## 07/21 
- [x] Finished inputing all of the questions on the interface when clicked 
- [x] Thought about how to ask the types of severities for `adl` (needs support, needs some support, or does not need support)
- Need to have the interface show up how many diagnoses out of the total number of diagnoses have been selected when a certain checkbox or radio button has been selected

## 07/20
- [x] Finished writing questions to put on the interface for clinicians to answer
- [x] Started to make certain questions show up when a certain category is clicked using jquery

## 07/19
- [x] Continued writing questions to put on the interface for clinicians to answer

## 07/18
- [x] Finished creating subcategories
- [x] Started writing questions to put on the interface for clinicians to answer

## 07/17
- [x] Continued working on creating subcategories 

## 07/14
- [x] Divided up the different categories and put evidence and symptoms of each together. 
- [x] Started creating subcategories (done with `attachment` and `cogdev`) -- there were a few weird ones

## 07/13
- [x] Used JQuery to make the onclick work (If you click on the domain, the website will show you the list of categories in that domain)
- [x] Had problems with SQL regarding the data where there was only one symptom with that category. 

## 07/12
- [x] Worked on designing the interface

## 07/11
- [x] Talked to Jordan about the interface (probably should have started the interface when other people were working on clustering) 
- [x] Started creating the interface -- domains and heading 

## 06/27
- [x] Discussed the design of the interface with other lab members
- [x] I got our basic template of the interface to connect using Flask (_The CSS file should be in a folder called "static" which is on the same level as "templates"_)

I was not sure whether we would be keeping all the categories, completely getting new categories, or combining them. I think that we will wait until the cosine matrices are done to make this decision and move on to the interface.

## 06/26
- [x] Try more complex queries with more data tables 
- [x] Organize data tables -- check for duplicates

## 06/22 - 06/23 (Away for Vermont)

## 06/21
- [x] Tried with more complex queries with "or" (`somatic` or `sleep`)

## 06/19 - 06/20
- [x] Use Flask to go from webpage to database using Python 
- [x] Got Flask to return a specific query when a a certain button is pressed, using different parameters (tried one with `sleep` and one with `adl`)

## 06/15 - 06/16
- [x] Get Python to print something when button is clicked, using Flask 

_The html file should be in a folder called "templates" for the python to render the template._

## 06/14
- [x] Learn about Flask [Flask Tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world)
- [x] Make the webpage return a specific query when asked (go from database to webpage)

## 06/13
After talking to Jordan, we decided that instead of using Python, using Flask to connect our webpage and the SQL database would be better. 
- [x] Set up SQL, which will have all the data required to work as the database 
- [x] Divided up the dataset into each type of information

## 06/12
- [x] Created a Python program to convert CSV file into Json, which would substitute index numbers with actual information.

## 06/05 - 06/09
- [x] Change the original DSM Symptoms table into long and skinny format (All of the additional columns we added in the previous DSM symptoms table will be changed into just the types of different information.)

Using the original wide DSM Symptoms table, we decided to put it into two different tables called "Dataset" and "Relationship". Dataset file has `Index` and `Information`, which includes all kinds of data, including code, symptoms, evidence, general duration, episode duration, number of evidence required, etc. Relationship file has `from`, `to`, and `type`, where we put the indices of the data from the Dataset file into `from` and `to` and the type of information into `type`. 

Although the substance table was relatively quick because it was just a lot of repeat, this took a while for all of us because we had to go back and forth between Relationship table, Dataset table, DSM Symptoms table, and the actual DSM. It eventually lagged the Google Spreadsheet, so I had to use the Mac computer in the lab. Also, there were substance ones that had mild, moderate, and severe depending on the number of symptoms that were required, which also took a while for us to fix. 

**Make sure there are no duplicates in the information file!!!**

## 05/29 - 06/02
We continued finishing up the DSM symptoms table. There were a few ones we were not entirely sure about, which we marked yellow. Also, we had those that had "Note" as a symptom, which we marked red because it did not have any crucial information that we would be putting on the interface, but just additional information which clinicians should watch out for. We finally finished the long and wide table. 

## 05/22 - 05/26
We decided to do some data wrangling. The categories `duration` and `onset` make our data less accurate, so we decided to fix that by adding columns to a copied data table called "DSM symptoms".  We divided the 20 chapters and assigned a few to each of us. We went through the DSM, diagnosis by diagnosis. We added a specifiers tab for the diagnoses that had the same code but had specifiers, such as mild, moderate, and severe. There was much confusion to a lot of us because there were different types of duration such as general duration, episode duration, episode frequency, etc. We kept on adding new columns to the datafile, which just made it long and wide. Also, when we were adding onset, we were not sure how to categorize them, whether by a specific number or a named category such as developmental age. There were also codes that had changed, compared to the book and the online version, so we had to keep it consistent. 

The substance tables took a while because there were more tables than we had imagined and the table just kept on getting longer and longer. Some of them had the same code but had different types of substances, so we had to change the code name of the diagnosis. Morganne ended up coming to answer many of our questions, which was very helpful. 
