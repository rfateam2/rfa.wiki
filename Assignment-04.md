## 1. In QA UTILS:

### 1.1 Create function getDbConnection()

Function will accept host URL and host credentials

Function will create a connection to mySQL DB we've installed

Function will return a connection object in case of success (-1 if not successful) NOTE: IT IS totally OK for us to use clear text passwords at this time everywhere

### 1.2 Create function getDbCursor()

Function will accept a connection and return a cursor, if success (-1 if not successful)

### 1.3 Create function queryDb()

*Create NO implementation for it yet, unless you're bored*

### 1.4 Create function buildURL()

Function to accept list of string and build URL-looking string, returning it if success. (-1 blah blah blah) 

Exam ple:

Local test server is string 0: "myhost.com"

REST API Path is string 1: "files/show_all"

string 2 is empty: ""

So, our string to return will be "myhost.com/files/show_all"

Note that we've put a "/" in string. BUT ONLY if it isn't there already (hint: check first and last chars of string)

### 1.5 Create function getHttpResponse()

This function is to take URL (as string), HTTP Method (as string), and parameters (as dictionary)

This function is to make HTTP request to URL provided and return a Response as is. (-1 blah blah blah) 

Inside of it, make a multiple code blocks for different HTTP methods: GET, POST, HEAD, DELETE, OPTIONS Exam ple:

if method == 'POST':

'''do something'''

return response if method == 'GET':

'''do something else'''

NOTE: Please do NOT use Python URLlib etc for this. Python module "Requests" - is all we'll need.

### 1.6 Create function getHttpResponseCode()

This function is to take a Response object and indicator (string or int) and returns a response code (or it's string representation) 

Exam ple:

response = getHttpResponse(URL, 'GET , dict)

stringCode = getHttpResponseCode(response, 'string')

intCode = getHttpResponseCode(response, 'int')

So, in first case our code is '404', but in second case it is 404

### 1.7 Create function checkEnv()
Write no implementation to it, but make it return True

***

Create a new python module, called mytest.py and write all test code (calls etc) for these functions there Use a mySQL DB and local apache server for all