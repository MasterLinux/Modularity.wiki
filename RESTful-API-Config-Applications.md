#Applications
This resource gets all applications of a specific user

###Request URL
> [base_url]/config/applications/[id]/

##Request parameter
**embed**=[embed_query]

see [Introduction#embed](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Introduction "Introduction")

##Response definition:
```JSON
{
	"meta": {Object},
	"objects": [{
		"id": {Number},
		"name": {String},
		"version": {String},
		"author": {String},
		"texts": {Object|null}, 	
		"pages": {Object|null},
		"tasks": {Object|null}, 
		"resourceUri": {String}
	}]
} 
```

##Response description
- **name** -> Name of the application
- **version** -> Version number of the application
- **author** -> Name of the application author

####embedded fields
- **texts** -> Array of each text used in the application
- **pages** -> Array of each page of the specific application
- **tasks** -> Array of each background task of the specific application