#Resources
Resource which contains all resources like texts of an application of a specific language.

##Response definition:
```JSON
{
	"meta": {Object},
	"objects": [{
		"id": {Number},
		"languageCode": {String},
		"languageName": {String},
		"resource": {
			"text": {Map<String, String>}
		},
		"resourceUri": {String}
	}]
} 
```

##Response description
- **languageCode** -> Language code of the texts, like "de" or "en"
- **languageName** -> Language of the texts, like "Deutsch" or "English"
- **resource** -> Object which contains all resources of the application of a specific language
- **resource.resource** -> Object which contains all texts of the application, for example

```JSON
...
"resource": {
	"text": {
		"module_textKey": "textValue",
		"module_anotherTextKey": "textValue"
	}
},
...
```
