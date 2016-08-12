**Week 12**
This week, I finalized some aspects of the visualization-- for example, I made it so that you can click and "expand" to have multiple diagnostic circles open at a time to aid in comparing two diagnoses. I also worked on the SURF essays I needed to complete, especially the abstract. Finally, I added necessary documentation to the files, as well as a description of what my next steps would be if I had more time. I then uploaded the completed files to github for future use.
***
**Friday, August 5, 2016**
I continued working on the visualization today. I added the text of the codeName to each circle. I then made it so that all of the circles are clickable, and when clicked on, they grow in size and change the text to display the symptom categories required for each. I tried to make it so that the circles would move to the foreground when clicked on, but this proved difficult. (You need to redraw all the elements, and draw this element last. I was unable to complete this feature.
***
**Thursday, August 4, 2016**
Today, I decided to change up the format of the visualization (at least for now) in order to avoid the problem I faced yesterday. Instead of organizing circles within circles, I decided to just put columns corresponding to each chapter. By the end of the day, I had circles that corresponded to the different diagnoses, all organized by chapter.
***
**Wednesday, August 3, 2016**
Going over the "Zoomable Circle Packing" demo (https://bl.ocks.org/mbostock/7607535) I am basing the visualization on, I noticed that there were a few differences between the json I was using to create the objects, and the one the demo used. Most notable, the demo had all of the circles as subsets of others. The main challenge with this would be the chapters, as the elements are not organized according to this information. I thus tried to alter my json to organize the information in the same way, but this proved difficult, especially because the code wouldn't even run on my machine.
***
**Tuesday, August 2, 2016**
Sam finished and sent me the tree format that will be used (once all the data comes in), so I was able to continue working on the application. When I went to add the entire list of diagnoses to the name-code combination, I stumbled upon a bunch of problems involving the fact that one of the files was importing as unicode instead of ascii. For some reason, the code would not run on my computer, but worked fine on Sam's computer. So, after running the code on her computer, I used that output as my file. Going back to the new tree format, I uploaded and implemented it to produce the questions, and I also fixed the log of symptoms.
***
**Monday, August 1, 2016**
Today I continued to work on the SURF completion requirements. Most prominently, I worked on the abstract for the 2016 Women in Science periodical, which is the most important piece of writing I will need to do.
***
**Week 10**
This week, I worked on formatting more of the information I needed, specifically connecting each code to its corresponding full name diagnosis. I had some trouble importing the information, because python was having trouble reading it. Once I figured this out, I continued to work on implementing the visualization, but before I was able to make much progress on this, I got stuck fixing some small bugs I previously had (some of which created other problems that progressed into not-so-small bugs). Finally, at the end of the week, I worked on the essays and follow-ups I have to complete for SURF.
***
**Friday, July 22, 2016**
I realized that I was missing information that would be necessary to implement the bubble formatted visualization, so I spent the day today collecting and formatting this information. I was able to add some of it to the json file I was previously working with, and began playing with it.
***
**Thursday, July 21, 2016**
This morning I was able to make a valid json file with the headers and codes that will hopefully help with the visualization. In the afternoon, I then worked on implementing this into the new code I am writing, and start the visualization process. After implementing the preliminary set up of what I had before, I met with Jordan to talk about what the final visualization will look like. We changed directions to a bubble format, and so I began to preliminarily outline what that will look like.
***
**Wednesday, July 20, 2016**
Continuing the busy week, I worked on converting the information from the csv of pivoted information into a json. I did this using python, which took me a while because I have not used it in ages and I had to remind myself of some things. By the end of the day, I realized that using built in json functions was not working out for me, since I wanted multiple jsons in one file, so instead I decided to write in the formatting manually. I also attempted to help JiWon with her trying to get the tree to work, and I told her I thought the easiest way to do this would be through a relatively simple recursive call, that could even be built off the first code she found. However, since I was busy with the rest of what I was doing, I was unable to help her implement it.
***
**Tuesday, July 19, 2016**
Since I had the tree traversal working, I then began work to implement the visualization. However, this proved very difficult today because Ji Won, who is making the tree output, had lost some information from the tree, namely the right and left children, which is what my code so far is based on. Furthermore, the old file that did contain this information, did not contain the other information I needed for the visualization. So, I could only think about the problem conceptually until she was able to solve this. 
***
**Monday, July 18, 2016**
Today, I started working on reimplementing my d3 html to use the json tree format. Unfortunately, this basically will change everything about how I previously had the webpage working, from the tree traversal to the visualization. I do know how the outcome should eventually look, and I do have some background in d3 from my previous attempt. So, hopefully, this will help me in redoing the webpage. I started with just getting the tree to traverse through when yes/no is clicked, and was able to complete this by the end of the day.
***
**Friday, July 15, 2016**
Finally, Isha, Ji Won and I were able to meet and discuss the pipeline of the project. It took quite a bit of time to explain what exactly needed to be done, and what each side of the pipeline was producing, especially because Ji Won said she could not understand the tree output. We then brainstormed what we needed to do and how to do it.
***
**Thursday, July 14, 2016**
Today, Isha was not in lab, so we were unable to have the meeting we had planed on having. Ji Won was working on a different project, so I did my best to keep working on the pipeline, and cleared up exactly what information I need, and in what format. I did not have access to the data that Ji Won and Isha would produce, so I couldn't figure out how to get from A to B.
***
**Wednesday, July 13, 2016**
Today we had the WPI visit.
***
**Tuesday, July 12, 2016**
I started trying to work on the pipeline from assuming we have the categories correctly identified. This proved challenging, because Isha and JiWon were busy so I only was able to start working from my end of the pipeline, which is the end point. So, I had to work backwards so to speak. 
***
**Monday, July 11, 2016**
Having a somewhat complete file, I tested it out by uploading it to Qualtrics. From there, I went through and figured out what adjustments needed to be made, and changed what I needed to in order for the survey to look the way I wanted it to. This included making sections bold and italics, indents, etc.
***
**Friday, July 8, 2016**
From home, I continued working on the survey. I studied the text formatting as much as possible, and made a text file that hopefully will translate into a formatted survey. I could not find how to make certain text italics or bold, but hopefully everything else will have been taken care of. Since I was at home, I was not able to actually test the file I created, so I will wait until Monday to see how it holds up.
***
**Thursday, July 7, 2016**
Working on the automated questions, I was able to get all the information I need and store it correctly. This took some work, since I had to clean up any excess on the diagnosis names, and since some codes included more than one (meaning I had to only look at the first code to get a name). I then began to read through the information about how the text file needs to look in order for the questions to turn out well, as it is quite specific.
***
**Wednesday, July 6, 2016**
I continued my work on the survey questions today. After saving the data, I started cleaning it a bit. I got rid of the symptoms without a code, as well as those categorized as duration, onset, or prereq. I also had to work on debugging a bit.
***
**Tuesday, July 5, 2016**
Today, I worked on creating the java file that will automatically generate the survey questions. Since reading and writing files in java is not something I had much experience with, it took some time for me to get adjusted. I then was able to import the two files with the data we need.
***
> Great! Let's catch up this afternoon (Jul. 7th) to chat about the automatically-generated survey questions you've been working on. We've also gotten 9 responses to the first survey, so let's incorporate those results into the dataset as well.

**Friday, July 1, 2016**
I worked on creating the second survey today. I preliminarily worked with Isha on figuring out which diagnostic categories to keep, and which to get rid of, as well as which we would ask about in the survey.

***
**Thursday, June 30, 2016**
Today, I started working on figuring out how to automatically determine the left/right code from the tree that is produced. This proved quite difficult, as Ji Won says she does not have the exact output that the tree will be in, so I could only plan out ways to accomplish this rather than test them out. 
***
**Wednesday, June 29, 2016**
I spent the day doing a combination of R tutorials and looking at lab websites to get ideas for how our own website could look. I also spent a good part of the day with Isha and Ji Won, working on making the tree produce the desired output.
***
**Tuesday, June 28, 2016**
I continued working on learning R today. However, a little after halfway through the day, I got quite tired of the constant tutorials and took a break to start possibly working on making a website for our lab. I started by looking at other labs' websites, and compiling a list of what I liked and what I didn't like about them.
***
**Monday, June 27, 2016**
I worked on more R tutorials today, starting from where I left off last week. 
***
**Friday, June 24, 2016**
Today, I was at the LACS (Liberal Arts Computer Science) Conference at Williams College.
***
**Thursday, June 23, 2016**
Isha, Ji Won and I continued to work on the poll. We decided that google forms did not have everything we needed, so we researched some other possibilities for what we could use to make the poll. We then started using Qualtrics, and transferred our questions there.
***
**Wednesday, June 22, 2016**
Today, I reconvened with Isha and Ji Won and explained to them where in the process of making the poll I was. I then continued to scrub the data, and remove any extra or unnecessary questions. Finally, we worked on making the actual google form that we are going to use to make and record the results of the poll.
***
**Tuesday, June 21, 2016**
I continued my work on the clinician poll today. I finished comparing all of the symptoms between how we had categorized them and how the clinicians had categorized them. I also found that many of the exact same symptoms were classified many different ways by the clinicians. I then went through all of the contested symptoms, and cleaned the data, both by getting rid of extra information and by taking away symptoms that could be adequately answered by a different one. For example, all of the symptoms regarding substance withdrawal should be classified the same no matter what the substance is, so I generalized the symptom and only included one version of this. At the end of the day, I was left with 80 questions. 
***
**Monday, June 20, 2016**
Working remotely, I finished the R tutorials I was working on. I then moved on to starting the poll to determine what the correct categorization for certain disputed symptoms are. Isha, JiWon, and I first worked together to understand exactly what the poll would be testing. I then moved on to going through the DSM Symptoms and the validated_classifications sheets, and marking the discrepancies between them. This proved more difficult than it would seem, as many of the symptoms only appeared in one of the two sheets. I finally found a system that worked for me, and got through about 1/3 of the symptoms. 
***
**Friday, June 17, 2016**
Today, I continued the R tutorials and almost finished everything I wanted to get through-- I only have a couple more tutorials to complete. 
***
**Thursday, June 16, 2016**
Once again, the data was not ready for me to continue working on my project. Instead, I worked on getting through R tutorials, and was able to complete a good amount of the first of two website tutorials I would like to get through until I can continue working on the Mental Health project.
***
**Wednesday, June 15, 2016**
This morning was spent mostly listening to/attending talks. In the afternoon, I looked at some of the things we had learned in the talks, and then started to learn R. However, I was not able to get very far in R before the end of the day.
***
**Tuesday, June 14 2016**
Today, we all took a trip to Worcester Polytechnic Institute, to meet with Professor Lane and his summer students and learn about both their projects and their school. This trip took the whole day, so I was unable to work on any other projects today.
***
**Monday, June 13, 2016**
I had a doctor's appointment today, so I worked remotely. I continued working with PhotoScan, and did research online to see what other people have found to work best. I tried to implement some of these ideas, and was able to get a good representation of an object I had taken pictures of. However, it is extremely small and far away in the view of the PhotoScan screen. I was not able to figure out why this was happening.
***
**Friday, June 10, 2016**
Since we are at the point where we need to wait for the clinicians to look through the data, and thus are at a bit of a standstill, I was not able to work on this project today. Instead, I started experimenting with the 3D Costume Scanning project. Installed PhotoScan, and started working with this, trying to figure out how I could get the scan to come out best. I tried different objects and different backgrounds, including keeping the background steady and moving the object, or keeping the object steady and moving around the object.
***
**Thursday, June 9, 2016**
After work yesterday, I thought of a way to make the most correct value go be indexed first in the list of possibly correct elements. I implemented that this morning, however this does not properly order all of the elements, it just puts the most correct one on top-- and it does not always work. I took a break from this problem and changed the green/red text indicating conditions that are met and those that are not to bold/crossed-out. I also changed all chapter numbers to the names of the chapters, and made each link to the chapter online. I then went back to trying to solve the previous problem. Finally, I was able to solve it, and the program is at a point where I cannot do much more with it until the data is a little more developed.
***
**Wednesday, June 8, 2016**
After getting the three sections to appear, I worked on consolidating the "possibly correct" dataset to make sure that when diagnoses move from the correct to incorrect areas, they do not leave gaps. I then tried to work on getting the correct area to organize itself based on how correct each diagnosis was-- the one in which everything is met is at the top, and as you go down fewer parts of the diagnosis are met. However, I had some trouble with this, so I took a break and moved on to displaying the questions that had been asked, and the answers to those. Once I got the log working, I started formatting the webpage a little more using CSS.
***
**Tuesday, June 7, 2016**
Today, I started playing with the real data, and began the process of applying the code I have so far to the symptoms we have. Since I did not yet have a tree to work with, I tried to make my code more receptive to what I knew was going to be coming in. For example, I would calculate when an answer was found assuming that I was given a binary tree which ended for all animals (or symptoms) on the same level. However, this is not likely going to be the case for the tree I do receive as data. I did, though, assume that each branch had exactly 0 or 2 children. I also worked on cleaning up the code, making it shorter or using functions when possible and appropriate. Once I had finished this, I worked on applying a subset of data to the webpage. Since none of this had yet been done automatically, I had to take a selection manually. I did so using one symptom from each chapter, to try and avoid repeats. I then manually created the csv and jsons that are used, and tweaked the code until this worked successfully. Finally, I worked on further organizing the code: starting everything center, moving things right if something is officially not met (turns red), and left if something is met (turns green).
***
**Monday, June 6, 2016**
I started the day trying to differentiate between symptoms that had been proven false, and those that were still possibilities. I started by trying to get the elements to move between svgs, then between groups, and was finally able to make the visualization work by moving the elements themselves using transform. I then worked on re-indexing the groups in order to consolidate the values upwards. This included needing to figure out how to get the current y value of a group, since they do not inherently have this attribute. Finally, I worked on getting the animals that have been proven wrong to order themselves based on which is most and least correct.
***
**Friday, June 3, 2016**
After finally being able to show multiple things in the svg, namely the animal name and code, I moved on to trying to convert the code array into individual objects of written symptoms. Once I was able to successfully display the code as a list of symptoms, I worked on formatting it and making it more legible. Finally, I started trying to change the color of the symptoms after button clicks, first being able to change the entire line to red or green depending on what was eliminated, and finally separating each object with a class and showing each symptoms are met and which are not. I then started work on the next stage, which is to further the visualization aspects by moving the incorrect diagnoses to a separate area while consolidating the not-yet-disproven diagnoses upwards.

> Hi Artemis! Really great work converting your code from hard-coded JS to d3. It's starting to look really good, and has given us a chance to see some of d3's idiosyncrasies early on! Let me know how the next stage is going, and let's see if we can get you a subset of actual diagnoses / symptoms to work with this week!

***
**Thursday, June 2, 2016**
I went back to trying to make the first file import (without objects) work, and eventually was able to do so using a csv file. I then went on to the object making for the visualization. I decided that, instead of starting with importing the file, since I was not completely sure what this file would need to look like/contain, I would start by using a hard coded data set to create the objects. I eventually was able to show either the animals or the codes, and thus tried to implement a way of showing both together. After trying many many different things, I got to the point where I could show one line of animal-code in the svg. However, the other 7 lines were not showing up. After needing a break from this, I decided to go back to trying to import the json file, and was able to successfully do so before the end of the day. 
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