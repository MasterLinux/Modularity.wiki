#Introduction
TODO write introduction

##Documentation legend
* Data type: **{ ... }**
* Placeholder: **[ ... ]** 

##Response structure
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