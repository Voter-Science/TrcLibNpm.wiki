This is the landing page to describe TRC's concepts and APIs. 

TRC is a REST service that provides data management. The primary case is managing contacts and filling out surveys via doing door-to-door canvassing.  TRC views the canvassing problem as filling out one giant CSV file ("data rectangle") where each row is a person and each column is a question to answer.  This is very similar to the source-control problem in the software industry of having many developers all working on a project together. As such, TRC is conceptually similar to a source-control system. There are source documents (the CSV file) and users. Users can make a branch of the source document to view the subset they're working on. Submitting answers to a question about a person is like making a commit to the document.  

* See [[Sheets]] for more details on the concepts behind data rectangles. 
* See [[Expressions]] for TRC's expression language for viewing subsections of the data rectangle. 
* See [[REST API]] for the underlying REST API. 
