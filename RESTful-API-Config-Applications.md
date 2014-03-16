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
		"startUri": {String}, 
		"defaultLanguage": {String},
		"resources": {Object|null}, 	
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
- **startUri** -> Uri of the home page
- **defaultLanguage** -> The language code of the default language

####embedded fields
- **resources** -> Texts and other resources used in the application, see [resources docs](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Resources "Resources")
- **pages** -> Pages of the specific application, see [pages docs](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Pages "pages docs")
- **tasks** -> Background tasks of the specific application, see ???