## Friday 07/21/17  
### Accomplished  
* Continue exploring purity metrics and work on coming up with a function that will cluster repeatedly and graph how purity improves as k increases.  
* Edit the code that creates the csv that I send to Kelly for the bubble chart, adding the chapter info into the data so she doesn't have to run it through another program.  
* Continue analysis now that we have a visual that includes not only chapter and names of diagnoses, but also hoverable cluster number and top ten determining word chunks for those clusters.  
* Discuss with Jordan and Kelly all possible future steps with this project in terms of . Hopefully I can continue to contribute in the fall!

## Thursday 07/20/17  
### Accomplished  
* Build bar charts using Tableau (as mentioned in yesterday's "To Do" list) showing the chapter components of each cluster. Note the jumbled effect, how so few clusters consist of purely one chapter.  
* Run clustering on a variety of k values as Kelly studies the Average Silhouette Width method, up to k = 47, without ever reaching a semblance of cluster purity. Each time keep examining the effects on cluster patterns.  
* Try deleting phrases like "unspecified" and "other specified" from the data before clustering. See how those two distinct clusters are broken up, but still hang around each other.  
* Note how, even when unspecified and other specified are accounted for, few chapters are represented in only one cluster.  
* Start to look through suggested outlines and examples of SURF abstracts. Begin thinking about how to outline a summary of the summer's work.  
  
## Wednesday 07/19/17  
### Accomplished  
* Resolve confusion during a morning spent in damage control mode after most parts of our clustering and visualization process seemed to break down. Find the one line of code making it all go awry, fix it, and verify that all's back to normal. Remember how great it feels when everything runs correctly.  
* Team-code a little python program with Kelly to find how many of what chapters appear in which cluster. (And it all started with sticky notes!) Puzzle over how to use this information to quantitatively compare clusters with chapters.  
* Export, format, and save a document with the ten most important phrases for each cluster for further analysis.
### To Do  
* Make a stacked bar chart where x axis is cluster (k=20) and color of bar is chapter by both raw count and percentage to show purity (or lack thereof) in clusters and more easily compare how the chapters break down.  
* Make a graph like our elbow chart that shows percentage of pure (one-chapter) clusters as k increases.

## Tuesday 07/18/17  
### Accomplished  
* Learn about matrix multiplication and how to implement it in R.  
* Find cluster centroids' positions in the original data space (multiplying by the inverse of the rotation matrix).  
* Get the most impactful dimensions (phrases) for each centroid (and therefore cluster) by plugging in and tweaking the function that Jordan outlined for me. (Thank you!)  
* Compare phrases with the diagnoses in the clusters they help determine, and come to the conclusion that our program is running correctly, giving us some nice, interpretable results. Yay!

## Monday 07/17/17  
### Accomplished  
* Redirect R fiddling from trying to find a row max for each diagnosis to trying to assess each cluster based on its centroid and converting back from PC-space.  
* Read around and explore R.
* Analyze bubble chart and talk out the patterns with Kelly at different numbers of clusters, then later once chapters have been added to the visualization.
### To Do  
* Talk to Jordan about how to successfully convert centroids back into original space. Resolve the feeling of spinning my wheels, understanding what needs to be done but not how to do it.

## Friday 07/14/17  
### Accomplished  
(I forgot to document this day. I know I did a lot of reading up on the web, but I can't recall much else... oops.) - 07/20/17

## Thursday 07/13/17  
### Accomplished  
* Twisting and shuffling the datasets around to a format where each code has all tf-idf values, an index, and its assigned cluster. Much trial and error.  
* A bunch of sparring with R that seems really puzzling in the moment, but then seems silly in retrospect as soon as I figure out what was wrong.  
* Work with Ji Young and Yue on calibrating and testing the eye tracker. Play catch with a brownie (for science).  
### To Do  
* Find max tf-idf contributions for each diagnosis, and the scores' corresponding phrases. Determine how we want to find each cluster's primary contributing phrases.

## Wednesday 07/12/17  
### Accomplished  
* Start looking into what diagnoses are grouped together. Like seen in the PC1 v PC2 plot, run into a first one that seems cohesive, but others that get fuzzier. Get distracted by changing output. (Thanks for the help, Jordan!)  
* Keep talking about appropriate k values and number of PCs to retain, still without coming to any conclusions. (See second "To Do" item.)  
* Learn about accuracy of translating between original data space and PCA space, and decide to stay safe for now by including all PCs to get back un-distorted data. Convert data back from PCA space into our original dimensions.  
* Help some Smith Sustainability interns refine a cycling wiki-survey interface. That was cool.  
### To Do  
* Figure out how to retain the cluster labels as we re-translate the data back into our original dimensions, or if they're already being retained, figure how to access them.  
* Appropriate k values and number of PCs may come down to how we feel about the cohesiveness of the groups when clustered using different specifications, which we'll be able to better see with the program Kelly's writing for looking at all the diagnosis titles side-by side using the cluster output.

## Tuesday 07/11/17  
### Accomplished  
* Examine the PC1 v PC2 scatterplot Jordan helped us by making, noticing where clusters already begin to separate themselves, and where some of our phrase dimensions all tell us the same thing.  
* Generate ROC curve showing cumulative percentage of data variance explained by each consecutive principal component. Admire the beautiful arch.  
* Delete the rest of the word chunks we've decided to exclude, mainly diagnosis names. Generate the curve again without these phrases and observe how its initial slope and arch increased slightly. (Yes!)  
* Generate "elbow plot" showing within-group sum of squares for each increase in k clusters. Note that although there may not be a discernible elbow, there are rules of thumb to help us land on a suitable k value.  
* Help Ji Young and Yue brainstorm what categories belong in which domains, talking through examples and creating lists on the whiteboard.  
* Cluster, then create a scatterplot matrix with points colored by which cluster they were assigned to. Each plot compares to PC dimensions, showing how each helps to separate out groups.  
* Ask a bunch of questions and talk over how to conceptualize this process with Jordan and Kelly.
### To Do  
* Start printing out the contents of each cluster and analyzing group cohesiveness using our domain knowledge.  
* Keep poking around until we figure out which number of PC dimensions and which value of k best describe the clusters in the data.  
  
## Monday 07/10/17  
### Accomplished  
* Catch up on Lucy's work from Friday, reading over her report document and discussing with Kelly the issues raised there.  
* Delete word chunks like numbers, redundant phrases and diagnosis names that will not prove useful in our analysis.  
* Learn about the concepts of Principal Component Analysis from Jordan, then continue to read up on the method through SDS 293 lectures and labs, and a bit of Googling.  
### To Do  
* Begin applying PCA to tf-idf data.  
* Ask Jordan about the potential connections revealed by diagnosis names used in separate diagnosis descriptions, suggesting considerable overlap.  
  
## Thursday 07/06/17  
### Accomplished  
* Work with Jordan on getting program to generate tf-idf matrix to run in parallel.  
* Adjust the way we generate tf-idf to a method that gives us more options for output and tweaking the process.  
* Start to focus into the cosine similarity and tf-idf output we do have, reading through diagnoses to see how well the scores are picking up on content, working toward a conclusion on the validity of our categories so far.
  
## Wednesday 07/05/17  
### Accomplished  
* Write program with Lucy to compute tf-idf for every phrase in the DSM, currently working with n-gram size 6. (So much tinkering and debugging!)  
* Discuss appropriate n-gram granularity, considering the amount of specificity or nuance we want our program to pick up on.
* Decide with Jordan's help to narrow down the clustering dimensions by creating a data frame of the score of each phrase for each diagnosis, then omit the phrases that have sufficiently small maximum scores. This will hopefully mitigate the high-dimensionality problem I was learning about on Monday.  
### To Do  
* Talk to Jordan about n-gram plans and program efficiency.
  
## Monday 07/03/17  
### Accomplished  
* Read up on the "curse of dimensionality" and try to work out a way we can effectively cluster in thousand-dimensional space, especially when our data has such small values.  
* Finish going through text file to ensure that the analysis we're doing is based off of complete data, as last mentioned on Thursday.  
  
## Friday 06/30/17  
### Accomplished  
* Research how to do k-means clustering (based on Euclidean distance) on cosine similarities, read a number of discussions on stack overflow and cross validated.   
* Realize through discussion with Lucy that to cluster we won't be using cosine similarities, but instead we'll be taking a step back to the high-dimensional space where each word group is a dimension.  
* Really talk out the meaning of the dimensional structure and forge an outline for the code to get us there.  
### To Do  
* Write the code Lucy and I discussed to find each phrase's tf-idf for clustering.

## Thursday 06/29/17  
### Accomplished  
* Write a program to read data on different diagnoses' chapter, code, and cosine similarity with each other from a csv and create a JSON file by way of a python dictionary. Start out with sample data and work up to the whole deal. Adjust to include names and try to discard spaces for Kelly. Hit a couple of road blocks with hidden characters along the way.  
* Continue working to make sure that the text data we have is comprehensive. Start to question where we included the codes of some diagnoses' subsets, but not others. Keep searching out tables.

## Wednesday 06/28/17  
### Accomplished  
* Finish making sure there are no more missing codes or out-of-sequence lines in dsm-text(1).txt.  
* Try running the entire text through the cosine similarity program. (My mac quit around 2 hours.)  
* Start the process of making sure no tables' codes have been emitted.  
### To Do  
* Continue searching out tables' contents in text file, starting where I left off in the anxiety chapter.  
* Write a program to format another csv into a json file of cosine similarity values.
  
## Tuesday 06/27/17  
### Accomplished  
* Finish (for the time being) code converting the code/chapter csv into json.  
* Edit chunks of DSM text both from Lucy's files and Jordan's scraped text by both enacting small edits to make the text readable (replacing non-ascii characters, adding a space after every period), and in some cases inserting missing codes or reordering out-of-sequence lines that would cause faulty cosine similarity program output.  
* Run Lucy's dsm text files through cosine similarity to check for time and functionality, then search out and resolve repetitive codes when the issue arises.  
* Discuss bigger-picture project direction and the place of text mining in the objectives of the project. It's always good to have a little perspective.  
### To Do  
* Finish making sure there are no more missing codes or out-of-sequence lines in dsm-text(1).txt.
* Try running the whole shebang through the cosine similarity program. (I'm betting on 32 minutes.)

## Monday 06/26/17  
### Accomplished
* Install a bunch of packages (with a measure of difficulty) to facilitate the cosine similarity matrix.  
* Try a few methods of formatting a list of dictionaries into a JSON file.
* Run & fiddle with cosine similarity code to make it workable on a mac.

## Wednesday 06/21/17  
### Accomplished  
* Resolve both the issues with nltk and the confusion about DSM text.  
* Work on eliminating the duplicates and emissions by using a new method of combing through our symptom data for discrepancies between the two tabs.  
* Butt heads with another package. I have much to learn, I guess.
### To Do  
* Road trip!  *beep beep*

## Tuesday 06/20/17  
### Accomplished  
* Outline, practice, and time my micro-talk for the Development Gift Officers. I was nervous, but it went well.  
* Work through the cosine similarity matrix code with Lucy, changing the approach to creating the data frame and assigning its values. Yay for efficiency!  
* Give the matrix code new practice runs with different groups of sample diagnoses. It's working smoothly, revealing no glaring issues with our categories YET. However, symptoms that are often repeated verbatim (like adl) result in misleadingly high similarity measures compared with symptoms that are largely the same but are less repetitive.  
* Skim through our newly scraped DSM file (again: thanks, Jordan!). Puzzle over how to clean the raw text of all the extraneous, un-differentiated sections like "Prevalence" that come after the diagnostic criteria.  
### To Do  
* Figure out how to pare DSM text down to only diagnostic sections.  
* Try out the matrix on all the diagnoses!! (woah)
* Figure out how to get nltk to quit giving me trouble. I won't lie, I'm a bit embarrassed I'm still having problems.  

## Monday 06/19/17  
### Accomplished  
* Help to Lucy on her document similarity matrix endeavors, by talking it out and searching the web for hints.  
* Discuss some new ideas for the interface with Jordan (thanks, Jordan!), chew on them for a while, then relay them to lab mates, in terms of starting the clinician at a higher level of categorization (domains), and more active back end to ensure we ask only the most relevant questions.  
  
## Friday 06/16/17  
### Accomplished  
* Continue to read up and get a better handle on nltk and NLP in general. Try to wrap my head around all the symbols used in explanation of documents as vectors, cosine similarity, and why inverse document frequency is an important metric.  
* Discuss with Kelly and Ji Young the interface format ideas I drew up on Tuesday. Talk together about pros and cons, suggestions and possible variations.  
  
## Thursday 06/15/17  
### Accomplished  
* Read up on the functionality and philosophy of nltk.  
### To Do  
* Finally figure out how to get the package onto my computer. (I might need your help in the morning.)

## Wednesday 06/14/17  
### Accomplished  
* Try to align questions asked in the clinician forms with the sorts of information included in our data, find some potentially useful ways to group symptoms for/in the interface.  
* Start to learn from Lucy about NLTK for Python.  
  
## Tuesday 06/13/17  
### Accomplished  
* Draw up a couple of interface format ideas, one based on Morganne's suggestions of a straightforward design asking one thing at a time, the other closer to a WebMD format.  
> Nice! I'd love to see them tomorrow (6/16) when I'm back on campus
* Jot down pros and cons for both ideas, and some possible variations that might address different issues.  
* Share my rough ideas with teammates.  
### To Do  
* Look over the document Jordan posted with clinician questions to help hone my ideas.  
* Share and discuss my outlines more fully with my lab mates.  
  
## Monday 06/12/17  
### Accomplished  
* Correct the duplicates in my section, including rearranging the connections in the Relationship tab to accomodate the deletions.  
* Begin wading into the breakdown of the DSM contents directly, getting a feel for symptom similarity across chapters and how the authors chose to handle the overlaps they knew about.  
  
## Friday 06/09/17  
### Accomplished  
* The last of my 800 rows.  
* Proofread to catch all the duplicates in my section.  

## Thursday 06/08/17  
### Accomplished  
* Wrestle with the organization of naming of sibling substance-related diagnoses, such as the twelve codes associated with all the slight variations on stimulant intoxication. Repeat with all illicit substances.  
* Have a couple of custody battles over which diagnoses belong in whose sections. (not really battles, but it was confusing)  
* Complete 120 more rows.  
  
## Wednesday 06/07/17  
### Accomplished  
* Successfully transfer 385 rows of the "DSM Symptoms" file information onto the "Dataset" tab of the "DSM_updated" file. Puzzle at the marked improvement in pace.  
### To Do  
* Only a couple hundred lines left in my 800-row assignment!  
  
## Tuesday 06/06/17  
### Accomplished  
* Complete 125 more rows on the "DSM Symptoms" file, creating a more concise representation in the "Dataset" tab of the "DSM_updated" file.  
* Realize that part of our organization of the old file led to unnecessary duplicates in the latter file. Sleuth around for twins and eliminate them, taking care not to cut off any entries in the "Relationships" tab of "DSM_updated". Come to the consensus that this should be done after all the entries are complete to lessen the hassle.  
### To Do  
* The rest of my 800-row assignment.  
  
## Monday 06/05/17  
### Accomplished  
* Discuss and decide how to rearrange our newly completed symptom data into a skinnier, more efficient format. Draw all over the white board trying to explain our ideas to each other.  
* Undertake the arrangement of our new node file, with a row for every detail of interest (symptom, evidence, code, diagnosis name).  
* Complete 103 rows of 800-row assigned share. Slow going, but not boring.  
### To Do  
* The rest of my 800-row assignment.  

## Friday 06/02/17  
### Accomplished  
* Finish symptoms, evidence, duration, min/max onset for my section of symptoms and review the rest of the table to make sure information is uniform and accurate.
* Read "The Conceptual Development of DSM-V" paper for a deeper understanding of our project's source material.
> Excellent - are you finding it helpful?  
It was an interesting read in light of the work we've been doing. It's good to be reminded that the book that may feel like a corn maze when we are trying to puzzle through it was in fact written with intention and expertise. I like having a better idea WHY the DSM can be so confusing.

## Thursday 06/01/17
### Accomplished  
* Continue working through "DSM Symptoms" data, adding structural information about diagnostic criteria and evidence. Most notably piecing together AD/HD and peeling apart the symptom rows in that diagnosis with multiple codes (done by encoding some symptoms as required absent with a "*NOT*" added to the beginning of symptom description).  
### To Do  
* Work through the table of codes involving substance abuse in chapter 2, including the addition and organization of 10 symptom rows for each of the 27 diagnoses.

## Wednesday 05/31/17
### Accomplished
* Muddle through about 100 of the first entries in "DSM Symptoms" table.  
* Work on distinguishing "specifiers" until project decision to disregard any specifiers without their own codes  
  
## Tuesday 05/30/17
### Accomplished
* Look through APA articles to determine most inclusive age range for phrases "developmental period", "early developmental period", and "school age."
* Finish reviewing first 40 entries in "data with duration by symptom, ageAtOnset min/max" table to make sure duration refers to diagnostic criteria, not prevalence description.
* Chase down "Premenstrual Tension Syndrome," a mystery diagnosis which no longer exists but is now used as a scale to measure another diagnosis.
### To Do
* Go through first 364 entries in "DSM Symptoms" table, checking with DSM to determine whether each symptom is what we consider a symptom, or evidence of a superseding symptom.
