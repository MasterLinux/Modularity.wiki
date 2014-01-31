#Pages
This resource gets all pages of a specific application.

###Request URL
> /pages/[id]/

##Request parameter
**embed**={Array[String]}

Extends the response with all modules of the specific page, so it isn't required to get the modules of a specific page separately. 

######Field names
* modules
* modules.[field_name]

For example:

	GET [base_url]/pages/?embed=[field_name]
 
	//embed with all modules of the page
	GET [base_url]/pages/?embed=modules

	//embed with all modules but with just the ID and the resource URI
	GET [base_url]/pages/?embed=modules.id,modules.resourceUri


**applications**={Array[Number]}

Filter parameter to get just the pages of specific applications, for example: 

	GET [base_url]/pages/?applications=[application_id]

	//for example:
	GET [base_url]/pages/?applications=0
	GET [base_url]/pages/?applications=0,3

##Response definition:
	{
		"meta": {Object},
		"objects": [{
			"id": {Number},
			"title": {String},
			"uri": {String},
			"modules": [{
				"resourceUri": {String}
			}],
			"resourceUri": {String}
		}]
	} 

##Response description
- **title** -> Page title which can be displayed in a title bar
- **uri** -> Navigation URI required by the navigator to navigate to a specific page
- **modules** -> Array of each module of a specific page
