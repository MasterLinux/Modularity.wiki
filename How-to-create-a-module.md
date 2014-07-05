#Module

##Life cycle
A module consists of the following 5 states which represent the lifecycle of it. So when the module loader creates a module defined in the config it calls the **onInit** function which is used to preconfigure the module. This function is called once at app start and never again. 

Whenever the user navigates to a specific page all modules in it will be created and the **onBeforeAdd** function is called. So you are able to prepare the module with the help of the navigation parameter in the given *NavigationEventArgs* parameter before the HTML template is added to the DOM tree.

If the module is completely added to DOM the **onAdded** function is called. This function can be used to manipulate the DOM of the module, for example to add additional HTML to it. Whenever the module expects the data from a request the **onRequestCompleted** function is called before onAdded n-times. So you are able to handle those data before the module is added to DOM. 

The **onBeforeRemove** function is called whenever the user leaves the page and the module will be destroyed. This function can be used to remove additional added HTML or to destroy third party libraries to avoid memory leaks before the template is removed from DOM.

At the end the **onRemoved** function is invoked when the module is completely destroyed and removed from DOM.    

	--------------------------------
	| 1) onInit(InitEventArgs e)   |
	--------------------------------
	        |
	        V
	--------------------        ------------------------------
	| 2) onBeforeAdd() |   -->  | 2.1) addRequestsToQueue()  |
	--------------------        ------------------------------
	        |                           |
	        V                           V
	------------------          ---------------------------------------------------------  
	| 3.2) onAdded() |          | 2.2) onRequestCompleted(RequestCompletedEventArgs e)  |
	------------------          ---------------------------------------------------------
	        |                           |
	        V                           V
	-----------------------     -------------------------
	| 4) onBeforeRemove() |     | 2.3) cancelRequests() |
	-----------------------     -------------------------
	        |
	        V
	------------------
	| 5) onRemoved() |
	------------------

##Module API
There are two ways to implement a module. Whereas the usage of an annotated module is preferred. So a handful of module annotations exist which are used to declare entry points for each existing event fired by a module.

To mark a class as module the **@Module** annotation exists, which expects the version number of the module as first parameter with the following pattern `"{int}.{int}.{int}{a|b}?"` like `"1.3.37"` or `0.8.15b`. The optional *a* and *b* character at the end of the version stands for alpha and beta.

```dart
@Module("1.0.0")
<class_impl>
```

In addition the module annotation allows to set some information about the author.

```dart
@Module("1.0.0", 
	author: "author name",
	company: "company name", 
	website: "http://www.example.com",
	eMail: "example@mail.com") 
	<class_impl>
```

In addition each module requires an init function which is marked by the **@OnInit** annotation.

```dart
@OnInit
<function_impl>
```

So the minimal implementation of a module looks like the following example.

```dart
library myLib.module;
       
@Module("1.0.0")
class ButtonModule {
	
	@OnInit
	void initButton(InitEventArgs args) {
		//initialize button
	}	
}
```
##Annotations
* [Module](wiki/Module-Annotation-Module)

###Life cycle Annotations
* [OnInit](Module-Annotation-OnInit)
* [OnBeforeAdd](Module-Annotation-OnBeforeAdd)
* [OnAdded](Module-Annotation-OnAdded)
* [OnBeforeRemove](Module-Annotation-OnBeforeRemove)
* [OnRemoved](Module-Annotation-OnRemoved)
* [OnRequestCompleted](Module-Annotation-OnRequestCompleted)

###Helper Annotations
* [Inject](Module-Annotation-Inject)
* [TemplateProperty](Module-Annotation-TemplateProperty)
* [ModuleContext](Module-Annotation-ModuleContext)
* [Navigator](Module-Annotation-Navigator)
* [NavigationParameter](Module-Annotation-NavigationParameter)
* [TaskQueue](Module-Annotation-TaskQueue)
* [RequestQueue](Module-Annotation-RequestQueue)

