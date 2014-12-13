```JSON
{
	"name": "Palmeras",
	"version": "1.0.0",
	"author": "Sven Lang",
	"startUri": "home", 
	"language": "de",
	"pages": [{
		"uri": "home",
		"title": "<resource_key>",      
		"fragments": []
	},{
		"uri": "contact",
		"title": "$contactFormTitle",      
		"fragments": [{
			"parentId": "<template_part_id>", /* id of a specific page template node */
			"modules": [{
				"lib": "de.lang.palmeras", 
				"name": "ContactForm",
				"config": {
					"rows" : 2
				}
			}]
		}]
	}],
	"tasks": [], 
	"resources": [{
		"languageCode": "de",
		"languageName": "Deutsch",
		"resource": {
			"text": {
				"contactFormTitle": "Kontakt",
				"contactFormIntro": "Kontaktieren Sie uns...",
			}
		}
	},{
		"languageCode": "en",
		"languageName": "Englisch",
		"resource": {
			"text": {
				"contactFormTitle": "Contact",
				"contactFormIntro": "Contact us...",
			}
		}
	}]
} 
```