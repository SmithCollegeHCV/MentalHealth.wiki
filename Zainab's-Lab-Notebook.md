## 12/2/07 ##
* Modified the scraper so that it gets the name of the diagnosis. 
* Pulled everything together in a .csv that has the following columns: the chapter, the diagnosis name, the assigned cluster, top words associated with that cluster, subjects in that diagnosis.

## 11/26/07 ##
* Worked on passive voice recognition and pushed code to Github.
* Started using Spacy which is another NLTK library.

## 11/19/07 ##
* Made the co-occurence matrix for bigrams. Thinking of ways to explore interesting patterns in it. 
* Working on saving the matrix to a dataframe.

## 11/06/17 ##
* Finished implementing bigram collocations to get the pairs of most frequently occurring words in each chapter.
* Pushed all code so far to git. 

## 10/29/17 ##
* Finished implementing K-means clustering which also looks for top most words in each chapter for culture related diagnostic issues
* Haven't pushed it yet because I still need to look into finding the optimum number of clusters.
* Also worked on the parser on the side to get the associated disorder subcategory for patterns. 

## Deliverable #1 ##
Algorithms:
* First part:
1. Term frequency-inverse document frequency method (TF-IDF) and then K-means clustering. TF-IDF is a normalization technique to decide the importance of a word relative to its occurrences in the corpus. K-means clustering uses Euclidean distances to decide which documents are closest to each other and calculates centroids.

2. To evaluate: take the average similarity of data points in each cluster

3. Iterate over different values of k to reach the optimum number of clusters

* Second part:
1. Re-create the TF-IDF matrix keeping the semantic structure intact.

2. Re-run clustering and compare results against the first part.


## 10/01/17 ##
* Pushed the more generic BeautifulSoup parser and also uploaded the text file with Culture Related Diagnostic Issues text.

## 09/30/17 ##
* Fixed mysql and Python installation issues to run the flask app locally. 
* Started looking into BeautifulSoup for the parser. 

## 09/24/17 ##
* Looked at differences between Inverse Document Frequency (IDF), Residual Inverse Document Frequency (RIDF), Latent Semantic Indexing (LSI) and multi-words.

## 09/23/17 ##
* Familiarized myself with the repository including code and documentation.
* Skimmed four papers for possible direction for the text mining component of the project:
    1. 	A Comparative Study on Feature Selection in Text Categorization
    2.  Using TF-IDF to Determine Word Relevance in Document Queries 
    3.  Avoiding Bias in Text Clustering Using Constrained K-means and May-Not-Links
    4.  A comparative study of TF*IDF, LSI and multi-words for text classification
* Note: Read (2) and (4) in detail.
