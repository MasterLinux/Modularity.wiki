#Fragments
This resource gets all fragments of a specific page.

###Request URL
> GET [base_url]/config/fragments/[id]/

##Request parameter
**pages**={Array[Number]}

Filter parameter to get just fragments of specific pages, for example: 

```
GET [base_url]/fragments/?pages=[page_id]

//for example:
GET [base_url]/fragments/?pages=0
GET [base_url]/fragments/?pages=0,3
```

##Response definition:
```JSON
{
	"meta": {Object},
	"objects": [{
		"id": {Number},
		"title": {String|null},
		"parent": {String},
		"modules": {Object|null},
		"resourceUri": {String}
	}]
} 
```

##Response description
- **title** -> An optional title which can be used for a navigation-bar inside a fragment
- **parent** -> The ID of the parent node (TODO: is there another solution?)

####embedded fields
- **modules** -> Modules of a specific fragment, see [modules docs](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Modules "modules docs")
