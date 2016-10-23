# Python 2.7 (default)
 
1. In the rfaUtils.py:

A. Implement a function, that accepts no parameters, called getLog

A.1 Function will create a log in the logs directory, will open in for writing in append mode

A.2 Function will name logfile, appending unique timestamp to program name (Like testrun_20161020_18:43.log)

A.3 Function will return the handler to the log file by calling log=getLog() A.4 * Function should check for possible errors and return int -1 in case something goes wrong

2. In the rfaUtils.py:

2.A.1 Implement a function, that accepts exactly two parameters: log and string, called qaprint

2.A.2 Function will write passed string to a screen and to a log file 

2.A.3 Function is not generating a return at this time

2.A.4 Don't forget about timestamps in logfiles. 

Maybe it is a good idea to write a separate function, called "getCurTime()"?.... Just an idea ;)

