#Modules
This resource gets all modules of a specific fragment.

###Request URL
> GET [base_url]/config/modules/[id]/

##Request parameter
**fragments**={Array[Number]}

Filter parameter to get just modules of specific fragments, for example: 

```
GET [base_url]/modules/?fragments=[fragment_id]

//for example:
GET [base_url]/modules/?fragments=0
GET [base_url]/modules/?fragments=0,3
```

##Response definition:
```JSON
{
	"meta": {Object},
	"objects": [{
		"id": {Number},
		"lib": {String}, //TODO rename?
		"name": {String},
		"template": {String},
		"config": {Object},
		"resourceUri": {String}
	}]
} 
```

##Response description
- **lib** -> Library of the module
- **name** -> Name of the module 
- **config** -> The config of the specific module, for more details see the specific module docs
- **template** -> The template of the module, see ??? 
