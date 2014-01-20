##API Specification
API specification for the application config

####Index
1. Pages
2. Modules 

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

#Pages
