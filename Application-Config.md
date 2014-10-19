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
			"title": "<resource_key>", /* key of the text resource to use as title */
			"orientation": "vertical|horizontal",
			"parent": "<template_part_name>", /* name or id of the page template div */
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