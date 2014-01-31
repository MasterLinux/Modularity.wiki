##API Specification
API specification of the application config

####Documentation legend
* Data type: **{ ... }**
* Placeholder: **[ ... ]** 

####Index
1. Authentication (OAuth)
1. Applications
2. Pages
3. Fragment
3. Modules
4. Texts 

#Response structure
Each response consists of the **meta** object and the result array called **objects**.

	{
		"meta": {
			"offset": {Number}, 
			"limit": {Number}, 
			"filteredCount": {Number},
			"totalCount": {Number},
			"next": {String|null},
			"previous": {String|null}
		},
		objects: {Array[Object]}
	}

In addition each object in **objects** provides an ID and a resource URI. 

	{
		"meta": {Object},
		"objects": [{
			"id": {Number},
			...
			"resourceUri": {String}
		}]
	}

The **id** is a unique ID and the **resourceUri** is a unique uri of an object and can be used to get access to it. The uri is the full path to the resource whereby the id is part of a specific resource path.  

**embed** parameter??? 

#Authentication

#Applications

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

###Response definition:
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

###Response description
- **title** -> Page title which can be displayed in a title bar
- **uri** -> Navigation URI required by the navigator to navigate to a specific page
- **modules** -> Array of each module of a specific page

#Modules
This resource gets all modules of a specific page.

###Request URL
> /modules/[id]/

##Request parameter
**pages**={Array[Number]}

Filter parameter to get just modules of specific pages, for example: 

	GET [base_url]/modules/?pages=[page_id]

	//for example:
	GET [base_url]/modules/?pages=0
	GET [base_url]/modules/?pages=0,3

###Response definition:
	{
		"meta": {Object},
		"objects": [{
			"id": {Number},
			"name": {String},
			"config": {Object},
			"resourceUri": {String}
		}]
	} 

###Response description
- **name** -> Name of the module which follows a specific name convention "namespace:module_name" 
- **config** -> The config of the specific module, for more details see the specific module docs
