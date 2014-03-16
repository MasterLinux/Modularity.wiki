#Texts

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
- **isDefault** -> Flag which indicates whether the text resource is the default 
- **languageCode** -> Language code of the texts, like "de" or "en"
- **languageName** -> Language of the texts, like "Deutsch" or "English"
- **texts** -> Array of each text
- **texts.key** -> Key of a specific text
- **texts.value** -> The specific text