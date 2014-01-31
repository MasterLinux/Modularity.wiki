#API Specification
This document contains each information about the API used in our framework. For more information how the framework works see ???

##Config
[Authentication (OAuth)](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Authentication "Authentication")<br/>
[Applications](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Applications "Applications")<br/>
[Pages](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Pages "Pages")<br/>
[Fragments](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Fragments "Fragment")<br/>
[Modules](/MasterLinux/Build_Ya_App/wiki/RESTful-API-Config-Modules "Modules")<br/>

##Modules


-- TODO create a page for each resource
-------------------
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
