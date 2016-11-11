**************************************************************************************
### 1. In the rfaUtils.py:
* A. Implement function called **getLocalEnv()**
 * A.1 Function will accept exactly one parameter (string): the name of **local.properties** file (hardcoded in rfaRunner)
 * A.2 Function will read the content of the file and will create a dictionary, where lvalue of the file becomes key and rvalue becomes a value 
 * A.3 Function will return that dictionary
 * A.4 Function should check for possible errors and return int -1 in case something goes wrong; try:
   *  TODO
    *  return prop_set
    * except OSError as err:
    *   qaprint(err)
    *   return -1
* B. Refactor your existing code, taking advantage of log_dir value (result of A)

**************************************************************************************
### 2. In the rfaRunner.py:
* A. Implement processing of command-line arguments: (argv)
 * A.1 accept --testrun=[0-10000] as a argument. (Ex: rfaRunner.py --testrun=42)
 * A.2 assign this argument as an int to trid variable (Ex: trid = 42)
 * A.3 all command arguments should be tottttttaly case-blind (--testRun should be the same as --TEstRuN)
 * A.4 please do not use argv processing libraries for this exercise. I know there are plenty, yes.
* B. Take advantage of argv[0] - refactor existing getLog() (in rfaUtils.py) to accept exactly one argument (file name) and generate logs with that parameter in mind
* C. [NOT CODE ACTION] Copy and rename your testrun.txt (txt file) according to command-line parameter you're supplying  A.1 (ex: 42.txt)

**************************************************************************************
### 3. In rfaUtils.py:
* A. Create a function ca **getTestCases**
 * A.1 Function will accept exactly one argum- the test run id
 * A.2 Function will read corresponding id.txt file (ex: getTestCases(trid) leads to open [].txt). yes. 42. 
 * A.3 Function will create a dictionary of dictionaries: 

`Text example (testrun.txt)

... 02|/auth/whoami|get|200|username ...

For this example: proposed* names (keys) are: (discussion?)

tcid|rest_URL|HTTP_method|HTTP_RC_desired|param_list`

> !!!Create a separate list for names above, do not ard-code them in code itself, we will change it ofas we progress!!!

   * A.4 Function will return that dictionary upon call from rfaRunner, like "test_cases=getTestCases(tri(quotes omitting)
   * A.5 Function will return -1 in case of error and will try to explain the reason (Ex: "T estRun 42 is not found", "Cannot open 42.tile for reading")

**************************************************************************************

### 4. Please use qaprint exclusively for printing help, info and debug messages
************************************************************************************** 

### *5. - and that will be given midterm as a.... Surprise!

T-t-t-t-t-t-that's all, folks

PS. No shame in asking, so you know...

PPS. I know that 3 is hard. We'll be talking it through, no worries
