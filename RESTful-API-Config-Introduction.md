#Introduction
TODO write introduction

##Documentation legend
* Data type: **{ ... }**
* Placeholder: **[ ... ]** 

##Response structure
Each response consists of the **meta** object and the result array called **objects**.

```JSON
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
```

In addition each object in **objects** provides an ID and a resource URI. 

```JSON
	{
		"meta": {Object},
		"objects": [{
			"id": {Number},
			...
			"resourceUri": {String}
		}]
	}
```

The **id** is a unique ID and the **resourceUri** is a unique uri of an object and can be used to get access to it. The uri is the full path to the resource whereby the id is part of a specific resource path.  

##Default query/filter parameter
The following list of query parameter are available for each request and are useful to filter the result set of the response.

###embed
The **embed** parameter is used to embed a response with resources which are in relationship to a specific resource. So you are able to embed the *fragment* resource with all related *module*s.

```
GET [base_url]/[path]/[resource]/?embed=[embed_query]
```

The value of the embed parameter is a query in the following format. The following antlr grammar is a simplified version but should explain how a embed query is defined.

```ANTLR
query
    : resource fieldList? parameterList? ('.' resource fieldList? parameterList?)*
    ;

fieldList
    : '[' field (',' field)* ']'
    ;

parameterList
    : '(' filter '_' value (',' filter '_' value)* ')'
    ;

field
    : 'title'
    | 'uri'
    | ...
    ;

resource
    : 'pages'
    | 'fragments'
    | ...
    ;

filter
    : 'offset'
    | 'limit'
    | ...
    ;

value
    : [a-zA-Z0-9]+
    ;
```

So a query will look like:

```
pages[title,uri](offset_1,limit_10).fragments
```
 