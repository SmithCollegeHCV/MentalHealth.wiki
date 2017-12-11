## Late November - December
- Turned ICD bluebook pdf into HTML file

### Goals
- Scrape ICD html file
- Clean data

## September - early November
- Worked on posters for VIS conference and MIT URTC
- Wrote and practiced URTC pitch
- Presented at URTC
- Preliminary ICD background research

## Fri 8/18
### Goals
- Double-check to make sure yesterday's discovery wasn't a sleep-deprivation enabled mistake, then share with everyone else on project
- ???

### By end
- Wrote up yesterday's findings
- Looked into more mixed-chapter clusters. Note: look into cluster 12 in the 20 cluster version. 
- Added more info to abstracts and cleaned them up a bit
- Started looking into cluster purity again

## Thu 8/17
### Goals
- Add lab logo to VIS poster
- Edit URTC submission
- Additional data analysis on clusters?

### By end
- Added lab logo to VIS poster
- Edited both versions of abstract
- Looked at some of the odd-diagnoses-out in the almost pure clusters. In some of the diagnoses, the keywords appear after "not"...as in, the behaviors exhibited are "not in response to" keyword

## Wed 8/16
### Goals
- Finish drafting VIS poster

### By end
- Finished VIS poster

## Tue 8/15
### Goals
- Edit SURF abstract for submission to URTC
- Plan VIS poster

### By end
- Added additional details to abstract for conference submission
- Sketched out VIS poster, started trying to lay it out in Google Slides

## Mon 8/14
### Goals
- Figure out what's been done since I last checked in at the end of July
- Figure out VIS poster requirements
- Finish methods and results section of SURF/URTC abstract/paper

### By end
- It seemed like not much had been done on the mental health project
- Found a few VIS poster layout examples
- Finished, edited and formatted SURF abstract
- Started working on another version of the abstract for submission to the URTC

## Fri 7/28
### Goals
- Make video ending smoother
- Make scale drawing slower

### By end
- Put a bit more empty space at the end and slowed down voice-over so it sounds a little less abrupt
- Slowed down animation and voice-over
- Re-recorded first sentence to cut some words
- Uploaded latest version to unlisted link on YouTube
- Couldn't figure out how to locate the iMovie file to send...

## Thu 7/27
### Goal
- Figure out what's going on with the URTC submission (for mental health project text-mining)

### By end
- Looked over and edited VIS paper again
- Cut VIS video down to 25 seconds
- Decided with Lucy and Maggie to submit either a poster or a lightning talk to the MIT URTC

## Wed 7/26
### By end
- Cleaned 12 clusters keyword data
- 12 clusters bubble chart now displays keywords
- Uploaded bubble chart and keyword data for 12 clusters to Github

## Mon 7/24
### Goals
- Add keywords and cluster number functionality to 12 clusters/30PCs bubble chart
- Calculate min number of clusters needed to achieve a purity of 1
- Figure out if Yue and Ji Young are writing the final report with us
- Respond to Lucy

### By end
- With Lucy, started writing SURF abstract
- Uploaded much of the PCA and bubble chart code and data to Github

## Fri 7/21
### Goals
- Display keywords in bubble charts
- Calculate min number of clusters needed to achieve a purity of 1
- Tie up loose ends
- Hangar send-off

### By end
- Cleaned keywords data so it could be read by d3.csv.parse()
- Displayed keywords and cluster number in box in bubble chart upon mouseover
- Talked to Jordan about future directions for project and next year
- Reached out to Lucy about co-writing SURF report

## Thu 7/20
### Goals
- Make clusters more separate
- Change number of clusters, visualize, and analyze

### By end
- Increased padding between clusters
- Changed color scheme to reduce similar colors
- Calculated optimal value of k through average silhouette width (ASW). I thought it might also come with an inborn purity value too, but it didn't
- Looked up various options for calculating purity. Haven't implemented any yet
- Created bubble charts for 33 and 47 clusters. Also for 20 clusters, removing "unspecified" and "other specified" as potential keywords
- Talked with Jordan about bubble and bar charts
- Added tooltip to display cluster number on mouseover
- Added box (eventually to display cluster keywords on mouseover)

## Wed 7/19
### Goals
- Vertically center text labels
- Analyze new 12 cluster data with 30 PCs

### By end
- Continued researching how to vertically center text labels. This is going on the backburner for now
- Fixed bug in R Markdown clustering/PC code that caused diagnoses to cluster illogically
- Cleaned and bubble-charted different numbers of clusters with different numbers of PCs to make sure R Markdown code was working properly again
- Cleaned 20 cluster data with 30 PCs and put it into the bubble chart
- Pair programmed a Python program with Maggie to find in each cluster the different chapters and the most common chapters
- Brainstormed some questions we have about the most common chapters data
- Discussed findings with Jordan
- Made bubble color based on chapter, rather than cluster number
- Started researching how to make distinctions between bubble clusters more prominent

## Tue 7/18
### Goals
- Vertically center text labels
- Split text by slashes and hyphens so words wrap more cleanly
- Analyze data

### By end
- Am still unable to center text labels. I did put the svgs all into one div but none of the vertical align methods/functions seem to work for moving circles with wrapped text
- Cleaned new 12 cluster data with 30 PCs and put it into bubble chart... I think we need to examine and discuss this one more. It looks really weird. There are lots of clusters with just one diagnosis in each.

## Mon 7/17
### Goals
- Vertically center text labels
- Check in with Maggie re: cluster key words
- Help Ji Young and Yue with interface?

### By end
- Generated data for 20 clusters
- Added chapters to cluster data and visualizations
- Fixed naming errors

## Fri 7/14
### Goals
- Get bubble chart to display different colors for each cluster
- Wrap text labels on bubbles
- Help Ji Young and Yue with interface?

### By end
- Bubble chart now displays different colors for each cluster
- Text label wraps inside each bubble (thanks Evan!)

## Thu 7/13
### Goals
- Finish filling in the names that the program couldn't find
- Analyze clusters

### By end
- Finished filling in the names that the program couldn't find
- Altered name/code matcher program so it would fill in all the names
- Looked over 7 clusters with Maggie and decided to do 12 clusters
- Ran 12 cluster data through name program
- Started building a bubble chart to display clusters
- Tried to wrap text labels on bubbles; haven't quite figured it out yet
- Looked into alternative data visualizations. Decided to stick with bubble charts for now unless anyone has a better idea?

## Wed 7/12
### Goals
- Print out the diagnoses and key words in each cluster
- Pare unimportant key words as necessary

### By end
- Printed out diagnoses in each cluster, exported to a csv
- Wrote a program to find corresponding diagnosis name for each codes
- Some diagnosis names were missing from the file I pulled the names and codes from, so I'm in the middle of filling in the blank names

## Tue 7/11
### By end
- Categorized old symptom groups with Ji Young, Yue, and Maggie
With Maggie:
- Displayed our data in the two ROC curves explaining the variance, graph showing the first two principal components, k-means cluster plot with principal components
- Played around with different numbers of clusters and principal components
- Discussed results with Jordan

## Mon 7/10
### Goals
- Read Lucy's notes
- Get caught up on what happened last week
- Get rid of meaningless/similar word chunks

### By end
- Read Lucy's notes
- Caught up on what happened last week
- Listened to Jordan's mini-lesson on PCA
- Removed some meaningless/similar word chunks from dataset
- Ran SDS293 lab 18 code in R Markdown
- Attempted to understand first halves of Jordan's two lectures on PCA
- Imported and accessed Lucy's tf-idf data in R Markdown

## Fri 6/30
### Goal
- Put cosine similarity data for based on binary codes and whole DSM into adjacency matrix

### By end
- Put data into adjacency matrices
- Tried to fix margins. They still look too wide if you want to display more of the label. If you try to make them smaller, they cut off a lot of the label.
- Tried to put tooltips on labels. Was unable to get them to display data from .json

## Thu 6/29
### Goals
- Put cosine similarity data into adjacency matrix
- Get tooltips to display cosine value

### By end
- Tooltips now display correct cosine values
- Fill color of squares in matrix now more accurately computed
- Added diagnosis names to codes
- Cleaned up/streamlined adjacency matrix code a bit
- Started looking into k-means clustering with cosine similarity, but it seems there's some uncertainty as to whether or not you can actually use cosine similarity with k-means (usually people use Euclidean distance). Looking into alternate clustering methods.
- Tried to get rid of all spaces in dictionary with full DSM data by using command-F and replace all. Sublime crashed. Microsoft Word has taken more than half an hour and is still going.

## Wed 6/28
### Goal
- Display all colors/cosine similarities in adjacency matrix

### By end
- Got adjacency matrix to work!!!
- Still trying to get tooltips to display the exact cosine value

## Tue 6/27
### Goal
- Figure out why 3-D array isn't being created correctly

### By end
- Cosine similarities are displayed diagonally; the others aren't showing up still.
- Team meeting

## Mon 6/26
### Goal
- Get adjacency matrix to work

### By end
- Fixed some formatting issues in sample JSON file
- Still debugging adjacency matrix. Diagnosis names show up on axes. 3-D array (not the display; the internal data structure) isn't being created correctly. Still not really sure why.

# Goals for the Week of 6/19
- Try to group the symptoms using sklearn.cluster
- Discuss interface look
- Start work on front-end of interface?

## Fri 6/23
### By end
- Worked on adapting Python clustering program for DSM text analysis
- Tried to run cosine similarity program with Lucy
- Put sample cosine similarity data into JSON format
- Put data into adjacency matrix. Doesn't work; need to debug.

## Wed 6/21
### Goals
- Help Lucy and Maggie turn results of python program (in csv?) into JSON format
- Put that json file into adjacency matrix

### By end
- Updated adjacency matrix code so it's compatible with D3 v4
- Removed some repeats from DSM table
- Learned about format for JSON

## Tue 6/20
### Goals
- Gift and development officers' event
- Figure out how d3 adjacency matrix works
- Plug in symptom and diagnosis data into python clustering program

### By end
- Participated in gift and development officers' event
- I think I know how Mike Bostock's adjacency matrix works and how the json data to be fed into the matrix should be formatted. I ran it on my own computer with a few style changes

## Mon 6/19
### Goals
- Figure out exactly how k-means clustering in sklearn.cluster works
- Plug in symptom and diagnosis data into python program

### By end
- Started turning DSM updated spreadsheet into dictionary using Python (needed for auto-clustering), then stopped b/c Jordan is going to write a web scraper faster
- Looked into how to create adjacency matrix - ran someone else's program, need to figure out how to put our data into it

# Goals for the Week of 6/12
- Finish & check over new format of DSM data tables
- Convert tables to JSON
- Finish & submit VIS paper

## Fri 6/16
### Goals
- Finish paper
- Finish VIS video?
- Fill out VIS poster submission form
- Submit everything for VIS poster
- (if time) look into how to cluster things with Python

### By end
- Finished paper
- Worked through more of Python clustering tutorial
- Talked with Maggie and Ji Young about Maggie's interface design ideas
- Made video storyboard
- Recorded video voiceover
- Attempted to help Ji Young figure out how to add diagnosis names to interface. I wasn't very helpful though lol

## Thu 6/15
### Goals
- Edit paper
- Write Morganne's expert's evaluation based on interview
- Finish VIS video script
- Finalize name of bubble interface
- (if time) look into how to cluster things with Python

### By end
- Edited paper
- Wrote Morganne's expert's evaluation based on interview
- I think we've narrowed our list of potential names down to 2

## Wed 6/14
### Goals
- Finish UW lecture on document similarities
- Help Lucy with cosine similarity Python program
- Write researcher interface portion of script for VIS submission

### By end
- Went through some of UW lecture
- Edited paper
- Tried to come up with some names for the bubble interface
- Wrote questions for expert evaluation with Morganne
- > conducted expert evaluation with Morganne for paper (may want to add a new page for your notes)

## Tue 6/13
### Goals
- Learn nltk

### By end
- Went through ch 1 of nltk book
- Worked on paper
- Started learning about cosine/vector similarity, Tf-Idf
- Wrote clinician interface portion of script for VIS submission

## Mon 6/12
### Goals
- Make criteria a and b qualifier for a. substances
- Fix evidences/symptoms for new withdrawal and tolerance
- Add category for new withdrawal and tolerance
- Help with table --> JSON code?
- Figure out correct format of DSM citation

### By end
- Made criteria a and b qualifier for a. substances
- Fixed evidences/symptoms for new withdrawal and tolerance
- Added categories for new withdrawal and tolerance
- Inserted citation into paper on sharelatex
- Edited paper draft
- Sketched out some ideas for interface - probably need to interview Morganne about workflow and get a closer look at the assessments they already have to fill out
- Started exploring nltk

# Goals for the Week of 6/5
- Standardize format of old DSM Symptoms table
- Reorganize table into long/skinny format
- Figure out what new interface will look like

## Fri 6/9
### Goals
- Finish DSM_updated table
- Fix the substance name formats
- In infos, change number of symptoms required for ch 16 substance disorders

### By end
- Fixed substance name formats
- Changed number of symptoms required for ch 16 substance disorders
- Started to fix withdrawal/tolerance
- Had team meeting with Jordan about project's direction

## Thu 6/8
### Goal
- 200 symptoms/evidence/types/ageOfOnsets/num_evidence_reqs

### By end
- Did about 300 symptoms/evidence/types/ageOfOnsets/num_evidence_reqs

## Wed 6/7
### Goal
- 200 symptoms/evidence/types/ageOfOnsets/num_evidence_reqs

### By end
- Did about 250 rows

## Tue 6/6
### Goals
- Finish copying names and codes into new table
- Attach chapters to each diagnosis

### By end
- Finished copying names and codes into new table
- Attached chapters to each diagnosis
- Copied and pasted about 100 symptoms/evidence/types/ageOfOnsets/num_evidence_reqs
- Corrected some duplicates

## Mon 6/5
### Goals
- Standardize format of old DSM Symptoms table
- Reorganize table into long/skinny format

### By end
- Copied over some codes and names into updated DSM table
- Added some new specifiers to specifiers tab in old DSM Symptoms table

# Goals for the Week of 5/30
- Fill in new DSM symptoms table
- Figure out why my Chrome browser won't load the last few columns of csv

## Fri 6/2
### Goal
- Finish specifiers for bipolar and depressive disorders

### By end
- Finish specifiers for bipolar disorder (Yue did depressive disorder specifiers)
- Filled in gaps in table; need to finish fixing codes for Bipolar I disorders
> You definitely got one of the harder chapters! Don't stress too much about getting it exactly right this time around (the authors of the DSM aren't even convinced they got it right!) - if you need to make simplifying assumptions, that's fine - just note them here.

## Thu 6/1
### Goals
- Finish symptoms/evidence
- Start revising SDS235 final paper for submission

### By end
- Finished symptoms/evidence
- Started depressive disorder specifiers

## Wed 5/31
### Goals
- Clarify bipolar specifiers
- Finish symptoms/evidence lines 365-465

### By end
- Decided to give up on bipolar specifiers for now
- Did some symptoms/evidence lines 365-437, asked for clarification on some in that range

## Tue 5/30
### Goal
- Finish bipolar specifiers

### By end
- Worked on bipolar specifiers; a few questions to ask Morganne/Jordan

## Fri 5/26
- Talked to Morganne
- Began adding duration to individual symptoms

## Thu 5/25
- Continued adding duration and age of onset data
- Wrote questions for Morganne's visit tomorrow