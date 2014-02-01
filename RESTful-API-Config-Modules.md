#Modules
This resource gets all modules of a specific fragment.

###Request URL
> /modules/[id]/

##Request parameter
**fragments**={Array[Number]}

Filter parameter to get just modules of specific fragments, for example: 

	GET [base_url]/modules/?fragments=[fragment_id]

	//for example:
	GET [base_url]/modules/?fragments=0
	GET [base_url]/modules/?fragments=0,3

##Response definition:
	{
		"meta": {Object},
		"objects": [{
			"id": {Number},
			"name": {String},
			"config": {Object},
			"resourceUri": {String}
		}]
	} 

##Response description
- **name** -> Name of the module which follows a specific name convention "namespace:module_name" 
- **config** -> The config of the specific module, for more details see the specific module docs
