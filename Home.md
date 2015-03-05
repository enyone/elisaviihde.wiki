API documentation
=====

\__init__(verbose)
-----
Initialize the elisa viihde session
* **verbose** *boolean* - print debug data to stdout during execution (defaults to False)
* *raises Exception* - on failed api call

login(username, password)
-----
Login with username and password
* **username** *string* - elisa viihde username
* **password** *string* - elisa viihde password
* *raises Exception* - on failed api call

islogged()
-----
Check if session is logged in
* *returns boolean* - on succesfull check

close()
-----
Logs out from elisa viihde and closes the session
* *raises Exception* - on failed api call

gettoken()
-----
Get sso authentication token
* *returns string* - sso auth token

getuser()
-----
Get logged in user info
* *returns dict* - user info

getsession()
-----
Get session cookies
* *returns dict* - session cookies

setsession(cookies)
-----
Restore existing session state
* **cookies** *dict* - persisted session cookies as dict

getfolders(folderid)
-----
Get folder information
* **folderid** *int* - parent folder id (defaults to 0, which is the root folder)
* *returns dict* - folder info
* *raises Exception* - on failed api call
