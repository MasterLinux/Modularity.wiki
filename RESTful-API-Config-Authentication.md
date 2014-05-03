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
**X-USER-NAME**=[user_name]

**X-USER-PASSWORD**=[user_password]

**X-APPLICATION-TOKEN**=[app_token]

##Response definition:
```JSON
{
	"meta": {Object},
	"objects": [{
		"id": {Number},
		"lastLogin": {String},
		"expirationTime": {String},
		"authToken": {String},
		"userId": {Number}, 
		"applicationId": {Number},
		"resourceUri": {String}
	}]
} 
```

##Response description
- **lastLogin** -> The date of the last login
- **expirationTime** -> Time when the token expires
- **authToken** -> Token required for each request to authenticate 
- **userId** -> ID of the user
- **applicationId** -> ID of the application
