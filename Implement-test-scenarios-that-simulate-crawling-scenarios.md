**Introduction**

This article is about Implementing test scenarios that in turn simulate crawling scenarios. To start with, test scenarios can be implemented by writing junit test cases. JUnit is a unit testing framework for the Java programming language. JUnit has been important in the development of test-driven development, and is one of a family of unit testing frameworks.

**The Task Definition**

* To Increase Test Coverage: 
Technique which determines whether our test cases are actually covering the application code and how much code is exercised when we run those testcases. Writing as many test cases as possible to cover the application code.

**Technical Description for the Solutions of the Task** 

Implement the test scenarios for the classes in which the methods need to be tested and run the test coverage of the complete project. 

**Few Classes for which the test scenarios is implemented**

* ZipArchiver:

ZipArchiver class has a method unzip which extracts the files from zipped format to normal format. The inputs are, a path where the zipped file is placed and is considered as source, a path where the extracted files will be stored and is considered as destination and if in case, if the zipped file is encrypted, password is provided, otherwise password is set as null. Expected output should be the files extracted from zipped file and the extracted files should be placed in the destination provided. 
 
Created a test class called ZipArchiverTest, getClassLoader() is used to specify the location of a Zipped file as source and also to specify the location to store the extracted files in the destination. Declared a variable to store the expected value. ZipArchiver unzip() method is called by passing source, destination and a null value for password. Unzip operation checks if the file is encrypted and then it extracts the files and in turn calls the listFilesIn() method which lists all the extracted files in the destination. This will be returned by the unzip() method and stored as actual_files.  assertEquals() is used to check whether both the expected (given) and the actual (actual_files.length) values are the same.  
 
If the expected and the number of actual files extracted are the same, then the test scenario is passed and in any other case it would fail.

* SqlBasedIteartor:

SqlBasedIterator retrieves the specified rows from the database using a select query and iterates through the result set to check if the third column contains a BLOB object. BLOB stands for Binary Large object which is a collection of binary data stored as a single entity by the database management system.  
 
To test this functionality SqlBasedIteratorTest class is created. Since this is a database retrieval, it requires a DB connection. Hence, DB connection is established using the driver manager and a dummy table is created. This code is included under createDB() method with annotation @BeforeClass which causes it to be run once before any of the test methods in the class. 
 
closeDB() method which contains the code is used to close the DB connection established. Annotation @AfterClass is used which causes it be run after any of the test methods in the class. 
 
1. Test Scenario 1: 
Trying to retrieve the rows from the empty table using a select query. Prepared statement is created by passing a select query and the parameters are set to specify the start and end of rows to be retrieved.  
 
An object is created for SqlBasedIterator. Using the same object hasNext() method of SqlbasedIterator is called. This method checks if there are any rows retrieved. If yes, it returns true otherwise false. Since, an empty table is considered, expected value is false. So, assertFalse(boolean value received from hasNext) should be passed. 
 
2. Test Scenario 2: 
Trying to retrieve and iterate through the rows from a table using a select query and to check if the third column is of type BLOB.  
 
Insert query is used to insert the values into the table and make sure the third column is of type BLOB. Prepared statement is created by passing a select query and the parameters are set to specify the start and end of rows to be retrieved. An object is created for SqlBasedIterator. Using the same object next() method of SqlbasedIterator is called and the returned value from next() will be compared to the expected value. Expected value is set by running the executeQuery() on prepared statement and storing the values of third column from the result set.  
 
assertArrayEquals() is called by passing the expected and actual values returned from next() to check if the both are equal. Test case will be passed if both are equal otherwise the test case is failed. 


