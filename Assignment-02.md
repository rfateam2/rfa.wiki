### 1. In the rfaUtils.py:
* A. Implement function called **getLocalEnv()**

_- создаем функцию getLocalEnv(prop_file)_
***

* A.1 Function will accept exactly one parameter (string): the name of **local.properties** file (hardcoded in rfaRunner)
>    _передаем в функцию путь к файлу /../../local.properties_
***

* A.2 Function will read the content of the file and will create a dictionary, where lvalue of the file becomes key and rvalue becomes a value 

>    разбираем файл пр стокам, и по "=", засовываем в слорварь формата 
>    prop_set = {log_dir: logs, test_server_URL: localhost, ... }_

* A.3 Function will return that dictionary

>    return prop_set

* A.4 Function should check for possible errors and return int -1 in case something goes wrong

**>     try:**
**>         TODO**
**>         return prop_set**
**>     except OSError as err:**
**>         qaprint(err) **
**>         return -1**

* B. Refactor your existing code, taking advantage of log_dir value (result of A)

>     ?

### 2. In the rfaRunner.py:
* A. Implement processing of command-line arguments: (argv)

>     Передача аргументов в файл. выглядит при запуске как python rfaRunner.py --testrun=42
>     --testrun=42 -обрабатывается в соотв. с проеделенными правилами, например, может быть обязатеотным, цифрой, и.т.д
>     для этого есть специальный модуль который парсит аргументы, нам его испрльзовать нельзя, но можно посмотреть как он 
себя ведет

* A.1 accept --testrun=[0-10000] as a argument. (Ex: rfaRunner.py --testrun=42)

>

* A.2 assign this argument as an int to trid variable (Ex: trid = 42)

>     trid = 42 - приняли из --testrun=42 (+ проверки опять с -1 и выходом)

* A.3 all command arguments should be tottttttaly case-blind (--testRun should be the same as --TEstRuN)

>     google

* A.4 please do not use argv processing libraries for this exercise. I know there are plenty, yes.

>     OK, пишем сами

* B. Take advantage of argv[0] - refactor existing getLog() (in rfaUtils.py) to accept exactly one argument (file name) and generate logs with that parameter in mind

>     getLog(test_fileneme_path) - становится таким и принимает строку к файлу. Строкуп передаем из rfaRunner.py 
>     test_fileneme_path = "путь к файлу 42.txt"
>     getLog(test_fileneme_path).

* C. [NOT CODE ACTION] Copy and rename your testrun.txt (txt file) according to command-line parameter you're supplying  A.1 (ex: 42.txt)

>     просто прерименовываем testrun.txt > 42.txt. Наверное хорошо бы написать сразу цикл для проверкиска .txt файлов в
>     определенной директории, создать лист с путями или дикшинари {#: path} и ранить все по порядку-, пр если один упал  
>     переходить к другому.  

### 3. In rfaUtils.py:
* A. Create a function ca **getTestCases**

>     def getTestCases(trid)

* A.1 Function will accept exactly one argum- the test run id

>     ^

* A.2 Function will read corresponding id.txt file (ex: getTestCases(trid) leads to open [].txt). yes. 42. 

>     

* A.3 Function will create a dictionary of dictionaries: Text ple (testrun.txt)

>     Как я понял это будет на выходе for_test_case = {01: { rest_URL: "/auth/whoami" , HTTP_method: "getHTTP_RC_desired: 
>     200 , param_list: "username,password"} , 02: { rest_URL: "/auth/whoami" , HTTP_method: "get" , HRC_desired: 200 ,
>     param_list: "uame,password"} ,}
>     что-то говорилось про списки возможных ответов, типа для HTTP_method и HTTP_RC_desired. Можно подумать, но надо видео посмотреть

... 02|/auth/whoami|get|200|username ...

For this example: proposed* names (keys) are: (discussion?) tcid|rest_URL|HTTP_method|HTTP_RC_desired|param_list
* !!!Create a separate list for names above, do not ard-code them in code itself, we will change it ofas we progress!!!

>     ээээ ? наерное имеется ввиду прочитать все файлы тесткейстов [0-10000] и внести в BD значение в соотввующие столбцы и 
>     считывать тест кейсы из BD, вносить новые, удалять старые

* A.4 Function will return that dictionary upon call from rfaRunner, like "test_cases=getTestCases(tri(quotes omitting)

>     return for_test_case

* A.5 Function will return -1 in case of error and will try to explain the reason (Ex: "T estRun 42 is not found", "Cannot open 42.tile for reading")

>     провкрки везде на -1

**************************************************************************************
* 4. Please use qaprint exclusively for printing help, info and debug messages
************************************************************************************** 
* 5. - and that will be given midterm as a.... Surprise!

>

T-t-t-t-t-t-that's all, folks

PS. No shame in asking, so you know...

PPS. I know that 3 is hard. We'll be talking it through, no worries
