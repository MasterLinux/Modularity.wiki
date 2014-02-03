#Pages
This resource gets all pages of a specific application.

###Request URL
> /pages/[id]/

##Request parameter
**embed**={Array[String]}

Extends the response with the fragments of the specific page, so it isn't required to get these fragments separately. 

######Field names
* fragments
* fragments.[field_name]

For example:

	GET [base_url]/pages/?embed=[field_name]
 
	//embed with all fragments of the page
	GET [base_url]/pages/?embed=fragments

	//embed with all fragments but with just the ID and the resource URI
	GET [base_url]/pages/?embed=fragments.id,fragments.resourceUri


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
			"uri": {String},
			"title": {String},
			"isDefault": {Boolean},			
			"fragments": [{
				"resourceUri": {String}
			}],
			"resourceUri": {String}
		}]
	} 

##Response description
- **title** -> Page title which can be displayed in a title bar
- **uri** -> Navigation URI required by the navigator to navigate to a specific page
- **isDefault** -> Flag which indicates whether the page is the home page
- **fragments** -> Array of each fragment of a specific page
