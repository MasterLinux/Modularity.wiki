#Applications
This resource gets all applications of a specific user

###Request URL
> GET [base_url]/config/applications/[id]/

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
		"defaults": {
			"fragment": {String},
			"page": {String}
		}, 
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
- **defaultPage** -> Uri of the home page

####embedded fields
- **texts** -> Texts used in the application, see ???
- **pages** -> Pages of the specific application, see [pages docs](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Pages "pages docs")
- **tasks** -> Background tasks of the specific application, see ???