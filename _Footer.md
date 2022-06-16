**22/03/2022**
* a brief introduction about the basic definitions used in the transaction field(institution, organisation, nbfcs, credentials, statements) and how things work in the company.
* an introduction to the all problem statements to work upon(credit card, FCU) and assigned with the one.

**23/03/2022**
* understood the problem statement a little more and the requirements of the project.  

**24/03/2022**
* leave for VTU externals 

**25/03/2022**
* got a detailed description of the problem statement.
* brushed up the python basics.
* learnt about some advanced libraries and uses.

**26/03/2022-27/03/2022**
* (Weekends)

**28/03/2022-29/03/2022**
* (_Research_) explored various tools required for pdf file scraping or to extract the data from the documents.
* camelot, tabula, pdfminer etc 

**30/03/2022**
* tried some useful ways to extract the data from the pdf using python.
* learnt more about pdfminer library .
* extracted words/text using pdfminer. yet not proper in order and in a proper structure.(problem : whitespaces, next lines elements) 

**31/03/2022-01/03/2022**
* read about data scrubbing(cleaning, wrangling,etc)
* looked for some courses based on data analysis i.e, to clean data and deal with the missing values, to manipulate data and summarize. 

**02/04/2022-03/04/2022**
* (Weekends)

**04/04/2022-05/04/2022**
* (sick leave)

**06/04/2022-07/04/2022**
* watched videos based on data analysis.
* read about tensorflow and keras, neural network, ways to comprehend and manage missing data.

**08/04/2022**
* tried to obtain a text in a proper required structure.
* obtained the text data.
* problem: missing segments, columnar structure

**09/04/2022-10/04/2022**
* (Weekends)

**11/04/2022**
* tried  with pre-processing step required in the project.
* (failed attempt) didnt get the  desired results, too many errors because of different formats.

**12/04/2022**
* stuck at obtaining data in well defined structure.
* discussed with the mentors.
* tried to find a new approach to the problem statement.(thought of calculating the no of misaligned words and use it as a feature).

**13/04/2022-14/04/2022**
* worked on the approach.

**15/04/2022**
* got the coordinates of all the required text, not in order
* requirement is different, required to calculate the coordinates of every text in the same order as in pdf.
* used camelot and tabula library to extract table data in the same order but couldnt get the coordinates. 

**16/04/2022-17/04/2022**
* (Weekends)

**18/04/2022**
* hopped back to the previous one(using pdfminer library) and worked on the data.
* explored the different ML algorithms that would be suitable to model.
* advantages and disadvantages, comparison between them. (yet to know more)

**19/04/2022**
* got the structure of the data in a right order using combination of camelot and pdfminer libraries,
* worked on the relative position of the text with the page.
* work left to check on different formats of pdf.

**20/04/2022**
* relative coordinates of all individual cells were retrieved.
* tracked many problems in the structure.
* problem : structural formats in different pdf.
* Algorithms feasible were selected.(still uncertain if they will work , have doubts)

**21/04/2022**
* stuck on rectifying the structural errors.
* redundant data were removed.(data cleaning)

**22/04/2022**
* (sync-up meet) told to redo the things and explore more.
* pre-processing was required in a different manner.

**23/04/2022-24/04/2022**
* (Weekends)

**25/04/2022**
* changes were done in order to retrieve the data in columnar manner with the coordinates.

**26/04/2022**
* extracting and giving structure to the data from pdf in a required manner is tougher than expected.
* still getting errors.
* worked on the presentation to be given as mid term.

**27/04/2022-28/04/2022**
* retrieved the data structure as required.
* presented the ppt of work done till yet to the team members.

**30/04/2022-01/05/2022**
* (Weekends)

**02/05/2022-06/05/2022**
* (exploration) how to implement the different selected algorithms.(one class Svm, isolation forest, etc)
* their efficiency, dataset requirement, load, train time and applications.

**04/05/2022**
* (exam leave)

**07/05/2022-08/05/2022**
* (Weekends)

**09/05/2022-10/05/2022**
* used one-class SVM to train the model
* due to multiple formats(>3) in training and testing data, model training was displaying errors.
* error: no data in particular column.

**11/05/2022**
* made changes accordingly.
* couldnt resolve the errors.
* error: camelot data reading was wrong, messing up the entire process.
* requirement: check if every pdf is giving proper result, and training in bulk.

**12/05/2022**
* still stuck at the same place. 
* asked mentor for the discussion.

**14/05/2022-15/05/2022** 
* (Weekends)

**17/05/2022**
* (sync-up meet) told not to use the camelot library with pdfminer for extraction as it could be expensive.
* and try out the bulk training again by myself.
* tried using just pdfminer library to get the results.

**18/05/2022-19/05/2022**
* retrieved without camelot and asked help(demo, or lesson)on bulk training.
* checked with every pdf(the results).
* error: outside table texts, some column disfunction. 

**20/05/2022**
* data extraction and pre-processing came along. Everything seemed to be right.
* continued with the model training.

**21/05/2022-22/05/2022** 
* (Weekends)

**23/05/2022**
* did the model implementation for two algorithms.
* discussed the results with the mentor.
* doubt: model training can be done iteratively or not.(keras say Yes, but is it possible for all the other models)

**24/05/2022**
* (sync-up meet) discussed the iterative training of the model.
* presented the results of the trained model(one Class SVM, Isolation Forest).
* task: to acquire the accuracy for the unsupervised training and the timeline for extracting and testing data. 

**25/05/2022**
* timeline for training and testing part was acquired.
* worked on calculating accuracy and the mid term presentation ppt.

**26/05/2022-27/05/2022**
* read about confusion matrix, accuracy score, score val score, and  various methods from sklearn.metrics to calculate accuracy.
* doubt: unsupervised learning,no labels for the data points in training and testing data, how to calculate.
* couldnt find anything on google, anywhere. 

**28/05/2022-29/05/2022** 
* (Weekends)
* training early approach :
               loop:      
                  -extract data from a pdf 
                  -train the model
* had doubts on this, so did again with appending data from the pdfs in one.

**30/05/2022-31/05/2022**
* on leave for college activites.

**01/06/2022**
* stuck on accuracy part. searched for research papers, journals.
* asked mentor for help.

**02/06/2022**
* was assigned with another guide(Senthil) to help as my guide was busy with the major Project.
* made me understand whats going on, what has to be done, where do i need help,(basically the whole project).
* shared the code.

**03/06/2022**
* shared the snippets of code, the data folders, 
* and made him understand the working of the whole code.
* got some ideas but he was not sure too, told to wait if any lead.

**04/06/2022-05/06/2022**
* (Weekends)

**07/06/2022**
* (sync-up meet with jatin)
* accuracy has to be calculated manually since no labels there.report has to be made.
* got 5 days for preparing the report for all the algorithms.

**08/06/2022-14/06/2022**
* validation process:
     manually checked for every outlier present in the pdf
     and compared it with the model prediction.
* submitted the report to the guide.

**16/06/2022** 
* (sync-up meet with everyone)
* report analysis.
* code share for review with programmers dairy.

