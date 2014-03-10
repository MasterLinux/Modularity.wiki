#Pages
This resource gets all pages of a specific application.

###Request URL
> GET /config/pages/[id]/

##Request parameter
**embed**=[embed_query]

see [Introduction#embed](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Introduction "Introduction")

**applications**={Array[Number]}

Filter parameter to get just the pages of specific applications, for example: 

	GET [base_url]/config/pages/?applications=[application_id]

	//for example:
	GET [base_url]/config/pages/?applications=0
	GET [base_url]/config/pages/?applications=0,3

##Response definition:
```JSON
{
	"meta": {Object},
	"objects": [{
		"id": {Number},
		"uri": {String},
		"title": {String},		
		"fragments": {Object|null},
		"resourceUri": {String}
	}]
} 
```

##Response description
- **title** -> Page title which can be displayed in a title bar
- **uri** -> Navigation URI required by the navigator to navigate to a specific page

####embedded fields
- **fragments** -> Fragments of a specific page, see [fragments docs](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Fragments "fragment docs")
