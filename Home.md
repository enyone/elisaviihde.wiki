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
* *returns dict* - current session cookies

setsession(cookies)
-----
Restore existing session state
* **cookies** *dict* - persisted session cookies as dict

getfolders(folderid)
-----
Get folder information
* **folderid** *int* - parent folder id (defaults to 0, which is the root folder)
* *returns list* - list of folders
* *raises Exception* - on failed api call

getrecordings(folderid, page, sortby, sortorder, status)
-----
Get recordings from folder
* **folderid** *int* - folder id (defaults to 0, which is the root folder)
* **page** *int* - page number (defaults to None, which fetches all recordings) (50 recordings per page if page set)
* **sortby** *string* - sort column name (defaults to "startTime")
* **sortorder** *string* - sort order (defaults to "desc")
* **status** *string* - recording status (defaults to "all")
* *returns list* - list of recordings
* *raises Exception* - on failed api call

getprogram(programid)
-----
* **programid** *int* - id of a recording (defaults to 0)
* *returns dict* - program info
* *raises Exception* - on failed api call

getstreamuri(programid)
-----
* **programid** *int* - id of a recording (defaults to 0)
* *returns string* - video stream uri
* *raises Exception* - on failed api call