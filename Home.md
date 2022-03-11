Use this python script to find out what branch of each project contributes to the total number of lines of code in your SonarQube instance.

Environment pre-requisites:

installing urllib3 and requests librairies.

`pip install urllib3`

`pip install requests`

Prior to running the script you need to update the SonarQube informations in the code,

`SQ_URL = 'http://localhost:9000/'`

`AUTH = ('admin', 'admin1')`

Then you can execute the following command,

`python locbyproject.py`

And you get the below output:

> There are 3 projects in your SonarQube instance

> Getting branches for all projects...

> Counting the number of lines of code...

> mytest master 372

> python master 363

> Total nuumber of lines of code in your SonarQube instance: 735


