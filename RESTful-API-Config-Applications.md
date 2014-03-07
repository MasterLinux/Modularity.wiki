#Applications
This resource gets all applications of a specific user

###Request URL
> /applications/[id]/

##Request parameter
**embed**={Array[String]}

Extends the response with the pages of the specific application, so it isn't required to get these pages separately. 

######Field names
* pages
* pages.[field_name]

For example:

	GET [base_url]/applications/?embed=[field_name]
 
	//embed with all pages of the application
	GET [base_url]/applications/?embed=pages

	//embed with all pages but with just the ID and the resource URI
	GET [base_url]/applications/?embed=pages.id,pages.resourceUri

##Response definition:
	{
		"meta": {Object},
		"objects": [{
			"id": {Number},
			"name": {String},
			"version": {String},
			"author": {String},
			"texts": [{
				"resourceUri": {String}
			}],	
			"pages": [{
				"resourceUri": {String}
			}],
			"tasks": [{
				"resourceUri": {String}
			}],		
			"resourceUri": {String}
		}]
	} 

##Response description
- **name** -> Name of the application
- **version** -> Version number of the application
- **author** -> Name of the application author
- **texts** -> Array of each text used in the application
- **pages** -> Array of each page of the specific application
- **tasks** -> Array of each background task of the specific application