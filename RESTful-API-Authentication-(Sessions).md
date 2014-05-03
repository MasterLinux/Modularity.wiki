#Sessions
This resource gets a specific session, creates a new one or deletes it.

###Request URL
To get a specific session
> GET [base_url]/sessions/[id]/

To create a new session
> POST [base_url]/sessions/

To delete a specific session
> DELETE [base_url]/sessions/[id]/ 

##Request header
**Accept**=[response_type]<br/>
Currently the only supported type is `"application/json"`

**X-USER-NAME**=[user_name]<br/>
The name of the user to login

**X-USER-PASSWORD**=[user_password]<br/>
The password of the user to login

##Response definition:
```JSON
{
	"meta": {Object},
	"objects": [{
		"id": {Number},
		"userId": {Number}, 
		"lastLogin": {String},
		"expirationTime": {String},
		"authToken": {String},		
		"resourceUri": {String}
	}]
} 
```

##Response description
- **lastLogin** -> The date of the last login
- **expirationTime** -> Time when the token expires
- **authToken** -> Token required for each request to authenticate 
- **userId** -> ID of the logged in user who owns the session