#Texts

##Response definition:
	{
		"meta": {Object},
		"objects": [{
			"id": {Number},
			"isDefault": {Boolean},
			"languageCode": {String},
			"languageName": {String},
			"texts": [{
				"key": {String},
				"value": {String}
			}],		
			"resourceUri": {String}
		}]
	} 

##Response description
- **isDefault** -> Flag which indicates whether the text resource is the default 
- **languageCode** -> Language code of the texts, like "de" or "en"
- **languageName** -> Language of the texts, like "Deutsch" or "English"
- **texts** -> Array of each text
- **texts.key** -> Key of a specific text
- **texts.value** -> The specific text