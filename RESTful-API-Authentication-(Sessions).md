#Sessions
This resource ist used to get a specific session by id, to create a new session or to delete a specific one.

#Get & create sessions
###Request URL
To get each existing or a specific session
> GET [base_url]/sessions/[id]/

To create a new session
> POST [base_url]/sessions/ 

###Request header
**Accept**=[response_type]<br/>
Currently the only supported type is `"application/json"`

**X-USER-NAME**=[user_name]<br/>
The name of the user to login

**X-USER-PASSWORD**=[user_password]<br/>
The password of the user to login

###HTTP status codes
**200** OK<br/>
Occurs if everything is OK ;)

**201** Created<br/>
Occurs if a session is successfully created

**400** Bad Request<br/>
Occurs if an error occured or a parameter is missing

**401** Unauthorized<br/>
Occurs if authorization has failed

**404** Not found<br/>
Occurs if the requested resource could not be found

#Delete sessions
###Request URL
To delete a specific session
> DELETE [base_url]/sessions/[id]/

###Request header
**Accept**=[response_type]<br/>
Currently the only supported type is `"application/json"`

**X-AUTH-TOKEN**=[auth_token]<br/>
The authentication token of the session to delete

###HTTP status codes
**200** OK<br/>
Occurs if session could be deleted

**400** Bad Request<br/>
Occurs if an error occured or a parameter is missing

**401** Unauthorized<br/>
Occurs if authorization has failed

**404** Not found<br/>
Occurs if the resource to delete could not be found

#Response definition:
```JSON
{
	"meta": {Object},
	"objects": [{
		"id": {Number},
		"userId": {Number}, 
		"lastLogin": {String},
		"expirationTime": {String},
		"authToken": {String},
		"isExpired": {Boolean},		
		"resourceUri": {String}
	}]
} 
```

###Response description
- **lastLogin** -> The date of the last login
- **expirationTime** -> Time when the token expires
- **authToken** -> Token required for each request to authenticate 
- **userId** -> ID of the logged in user who owns the session
- **isExpired** -> Flag which indicates whether the session is expired
