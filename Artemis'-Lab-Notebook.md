***
**Thursday, June 2, 2016**
I went back to trying to make the first file import (without objects) work, and eventually was able to do so using a csv file. 

***
**Wednesday, June 1, 2016**
Since I now have a working game, I started trying to have the same output using D3 instead of jQuery. This proved extremely difficult, especially since the files I read are used in extremely different ways. In one case, the data I pass should the correspond to visual objects, exactly what D3 is good at doing. In the other case, the data just needs to be read into an array, and used this way. I spent most of the day attempting to use D3 for the second case, converting the file I was reading through a txt, csv, tsv, and json. However, none of these seemed to extract the data cleanly. Thus, after a good amount of frustration, I switched to trying to make the first case work. However, I did not make much progress on this by the end of the day.
***
**Tuesday, May 31, 2016**
After working on the code for a while, I got stuck trying to implement a list of lists and access values and codes through this. I then took a different route, trying to instead implement the data using a JSON data structure. This caused quite a few changes to my implementation, from the file I was importing to how I was drawing the visualization text. I eventually got the program working, and changing the text color, by using a hard coded JSON structure. I then implemented it by reading a local JSON file.
***
**Monday, May 30, 2016**
Today was Memorial Day, so the lab was closed, so I did work from home instead. I started trying to implement the visualization of seeing each animal, or diagnosis, disappear accordingly after each question is answered yes or no. This took me quite a while, and I wasn't able to finish everything by the end of the day. I had to create and read in a separate file of each diagnosis and symptom, and then display these on the webpage. I decided that all the symptoms would start out black, and if one was met, it would turn green. Otherwise, if it had been tested and failed, it would turn red. By the end of the day, I had my vision for what the page should look like, and could display the general data, but had yet to find a way to change the colors of certain sections to reflect the state of that diagnosis' testing.
***
**Friday, May 27, 2016**
I continued to work on the game I had started creating, and was able to implement the buttons better so that they would disable after the answer is given. Before, they could still be pressed and the answer would be lost. I also was able to get the program to read a local file and get the data this way rather than a hard coded array. This took a while, since I had to use jQuery, something I was not previously familiar with. Finally, I was able to change the style of the webpage to make it more easily readable and understandable.
***
**Thursday, May 26, 2016**
I started work on a 20 questions sort-of game that uses a decision tree in order to start getting an idea for how the final project might work. In reality, I only used a 3 question game that can predict 8 animals in total. We are looking at this as though the animals themselves are the possible diagnoses, and the traits each has (big v. not big, eats grass v. doesn't eat grass, etc) are the "symptoms" of that animal. By the end of the day, I was able to get the game generally working, with yes and no buttons, using a hard coded array of the decision tree used. 
***
**Wednesday, May 25, 2016**
Having finished the D3 introduction, I was ready to start working more specifically on the Mental Health project at hand. In the morning, Sam gave a presentation about git in general, and how we will be using the software to share code and work together this summer. In the afternoon, Ji Won, Morganne, Jordan, and I had a long meeting about the project, going over the vision and necessities of the final design, as well as data Ji Won has extracted from the DSM (http://psychiatryonline.org/doi/book/10.1176/appi.books.9780890425596) and how to categorize it for future use. To finish the day, I started some git tutorials on Codecademy (https://www.codecademy.com/learn).
***
**Tuesday, May 24, 2016**
I spent all day continuing the tutorials on D3. After going through a few patches of feeling completely lost, I started to grasp most of the concepts. I finished the main tutorials on the website I was using (https://github.com/d3/d3/wiki/Tutorials), and by the end of the day I felt like I could probably understand a block of code using D3 pretty well, though I don't feel like I would be able to write it from scratch.
***
**Monday, May 23, 2016**
Today, I started off by taking the CITI test that certifies my ability to work with human data. I spent the rest of the day staring to learn D3, a javascript library that can be used as a visualization tool for data. I have a basic understanding if html and javascript, so I wasn't completely lost, but the concepts were very different from anything I've ever seen before, so it took me a while to really understand everything. By the end of the day, I had gotten through a few tutorials, though I was still very confused about most of the concepts. 