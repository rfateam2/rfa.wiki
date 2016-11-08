### 1. In the rfaUtils.py:
* A. Implement function called **getLocalEnv()**

_- создаем функцию getLocalEnv(prop_file)_
***

* A.1 Function will accept exactly one parameter (string): the name of **local.properties** file (hardcoded in rfaRunner)
> _передаем в функцию путь к файлу /../../local.properties_
***

* A.2 Function will read the content of the file and will create a dictionary, where lvalue of the file becomes key and rvalue becomes a value 

> разбираем файл пр стокам, и по "=", засовываем в слорварь формата
> prop_set = {log_dir: logs, test_server_URL: localhost, ... }
> в зависимости от значения конвертируем в int

* A.3 Function will return that dictionary

> return prop_set dictionary
> {'debug_mode': 0, 'test_server_URL': 'localhost', 'test_server_port': 80, 'test_db_port': 3306, 'db_pass': 'blah', 'db_user': 'blah', 'log_dir': 'logs', 'verbose_log_mode': 0}

* A.4 Function should check for possible errors and return int -1 in case something goes wrong

> try: (or "if/else")
>    ...
>     return prop_set
> except OSError as err:
>     return -1, err

* B. Refactor your existing code, taking advantage of log_dir value (result of A)

> log = getLog(log_dir_name, arg_dict["file_name"])

### 2. In the rfaRunner.py:
* A. Implement processing of command-line arguments: (argv)

> Передача аргументов в файл. Bыглядит при запуске как python rfaRunner.py --testrun=42 
> или python rfaRunner.py --TestRuN=42
> --testrun=42 -обрабатывается в соотв. с определенными правилами, например, может быть
> обязательным, цифрой, и.т.д, для этого есть специальный модуль который парсит аргументы, 
> нам его испрльзовать нельзя, но можно посмотреть как он себя ведет

* A.1 accept --testrun=[0-10000] as a argument. (Ex: rfaRunner.py --testrun=42)

> необходима проверка на вхождение в range(0,10001)

* A.2 assign this argument as an int to trid variable (Ex: trid = 42)

>     trid = 42 - приняли из --testrun=42 (+ проверки опять с -1 и выходом)

* A.3 all command arguments should be tottttttaly case-blind (--testRun should be the same as --TEstRuN)

> method .lower()

* A.4 please do not use argv processing libraries for this exercise. I know there are plenty, yes.

> На выходе из rfaUlils получаем словарь (в дальнейшем словарь будет рости) вида:
> {'file_name': 'rfaRunner', '--testrun': '42'}

* B. Take advantage of argv[0] - refactor existing getLog() (in rfaUtils.py) to accept exactly one argument (file name) and generate logs with that parameter in mind

>     getLog(test_fileneme_path) - становится таким и принимает строку к файлу. Строкуп передаем из rfaRunner.py 
>     test_fileneme_path = "путь к файлу 42.txt"
>     getLog(test_fileneme_path).

* C. [NOT CODE ACTION] Copy and rename your testrun.txt (txt file) according to command-line parameter you're supplying  

A.1 (ex: 42.txt)

>     просто прерименовываем testrun.txt > 42.txt.

### 3. In rfaUtils.py:

* A. Create a function ca **getTestCases**

> def getTestCases(trid)

* A.1 Function will accept exactly one argum- the test run id

> test_cases = getTestCases(trid)

* A.2 Function will read corresponding id.txt file (ex: getTestCases(trid) leads to open [].txt). yes. 42. 
> берем 42 из A.2

* A.3 Function will create a dictionary of dictionaries: Text ple (testrun.txt)
... 02|/auth/whoami|get|200|username ...

For this example: proposed* names (keys) are: (discussion?) tcid|rest_URL|HTTP_method|HTTP_RC_desired|param_list
* !!!Create a separate list for names above, do not ard-code them in code itself, we will change it ofas we progress!!!

* A.4 Function will return that dictionary upon call from rfaRunner, like "test_cases=getTestCases(tri(quotes omitting)

> return for_test_case
> {1: {'param_list': ['username', 'password'], 'HTTP_method': 'post', 'rest_URL': '/auth/login', 'HTTP_RC_desired': 200}, > 2: {'param_list': ['username'], 'HTTP_method': 'get', 'rest_URL': '/auth/whoami', 'HTTP_RC_desired': 200}, 3: 
> {'param_list': ['username', 'uuid=85e0be081f7e4c1b9234451fff6964c3'], 'HTTP_method': 'get', 'rest_URL': '/report/get', 
> 'HTTP_RC_desired': 200}, 4: {'param_list': ['username', 'uuid=85e0be081f7e4c1b9234451fff6964c3'], 'HTTP_method': 'get', > 'rest_URL': '/report/get_full', 'HTTP_RC_desired': 200}, 5: {'param_list': ['username'], 'HTTP_method': 'post', 
> 'rest_URL': '/auth/logout', 'HTTP_RC_desired': 200}}

* A.5 Function will return -1 in case of error and will try to explain the reason (Ex: "T estRun 42 is not found", "Cannot open 42.tile for reading")

> провкрки везде на -1

**************************************************************************************
* 4. Please use qaprint exclusively for printing help, info and debug messages
************************************************************************************** 
* 5. - and that will be given midterm as a.... Surprise!

T-t-t-t-t-t-that's all, folks

PS. No shame in asking, so you know...

PPS. I know that 3 is hard. We'll be talking it through, no worries

***
![](http://www.plantuml.com/plantuml/png/TLJ1Rjim3BtlAtZBXiO1TYs60KEmmu1X28hqR6WoxGYn9O-IqnPh_tsaRTboxLsSs7nyV8-ar2fzLHK2bUencDh3tmy0kbRUWxwWldwZwYQVVlmwFPxlGL75Brd6ZnCvZTuRMu4h9SarZR95LXkBWkiQjC7VmqV-V_l4WCE17syJVONXfzEg_cvla5HeoRLvQMgCTHvG5H0ko0LiO4gkrhyA40Iu1qPnPI0C7LbGK1WTZBEANlOSUheW8No6cwexZDcI2B-HHQE7Axv43i-V-6V0nhWQtW__CL6b-cjNvOMXtAg6bNdT_ubUZeGgCE6EKNx7EWbrS2mJJ0acGE7Gsrq0V3O-zBxqcE48N8jMj73k8D_O5T66n3_gH8RRjjIu1pRcUVBpE1d4oeBXG51D2tSHiXCXmSa0lEEwqgSdCYABDGynwMaKjjccOqTdfavb5EmibtfvwQXHOPwup94Ni2EIWKyuKEBV1vAbO-2G5h00fRMZGZwpbWtUjPupkpmgZpvLnCp5njwn3D_oMenbJN48ps6OGR9tWfqtJu2oQrm6T5z75jOd0-97qfSiU_qwpIhfpHBrvJNBjb3HAREsyub-wAn5wWqk7FSiStpm3IMvHWvkBYRUf_Jo5YaSoiLOX4_NnPfURe05OiMsB3lT2okcskbyElWm7gqqOyNStoSZTMpS1ktYG8odUWMBvtferSIyxzKaaVTkghKihfWEIsuD8RdJjP5vHQLzNWmEQNdK-VOF)
