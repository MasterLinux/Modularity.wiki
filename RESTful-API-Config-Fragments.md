#Fragments
This resource gets all fragments of a specific page.

###Request URL
> /fragments/[id]/

##Request parameter
**embed**={Array[String]}

Extends the response with all modules of the specific fragment, so it isn't required to get the modules of a specific fragment separately. 

######Field names
* modules
* modules.[field_name]

For example:

	GET [base_url]/fragments/?embed=[field_name]
 
	//embed with all modules of the fragment
	GET [base_url]/fragments/?embed=modules

	//embed with all modules but with just the ID and the resource URI
	GET [base_url]/fragments/?embed=modules.id,modules.resourceUri


**pages**={Array[Number]}

Filter parameter to get just fragments of specific pages, for example: 

	GET [base_url]/fragments/?pages=[page_id]

	//for example:
	GET [base_url]/fragments/?pages=0
	GET [base_url]/fragments/?pages=0,3

##Response definition:
	{
		"meta": {Object},
		"objects": [{
			"id": {Number},
			"fragment": {String},
			"modules": [{
				"resourceUri": {String}
			}],
			"resourceUri": {String}
		}]
	} 

##Response description
- **fragment** -> ID of the parent fragment
- **modules** -> Array of each module of a specific page
