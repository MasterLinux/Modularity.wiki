#Framework lifecycles

##Module
A module consists of the following 5 states which represent the lifecycle of it. So when the module loader creates a module defined in the config it calls the **onInit** function which is used to preconfigure the module. This function is called once at app start and never again. 

Whenever the user navigates to a specific page all modules in it will be created and the **onNavigatedTo** function is called. So you are able to prepare the module with the help of the navigation parameter in the given *NavigationEventArgs* parameter before the HTML template is added to the DOM tree.

If the module is completely added to DOM the **onReady** function is called. This function can be used to manipulate the DOM of the module, for example to add additional HTML to it. Whenever the module expects the data from a request the **onRequestCompleted** function is called before onReady n-times. So you are able to handle those data before the module is added to DOM. 

The **onNavigatedFrom** function is called whenever the user leaves the page and the module will be destroyed. This function can be used to remove additional added HTML or to destroy thrid party libraries to avoid memory leaks before the template is removed from DOM.

At the end the **onRemoved** function is invoked when the module is completely destroyed and removed from DOM.    

	--------------------------------
	| 1) onInit(InitEventArgs e)   |
	--------------------------------
	                |
	                V
	-------------------------------------------
	| 2) onNavigatedTo(NavigationEventArgs e) |
	-------------------------------------------
	        |                           |
	        V                           V
	------------------        ------------------------------------------------  
	| 3.2) onReady() |   <--  | 3.1) onRequestCompleted(RequestEventArgs e)  |
	------------------        ------------------------------------------------
	        |                           
	        V                           
	---------------------------------------------
	| 4) onNavigatedFrom(NavigationEventArgs e) |
	---------------------------------------------
	        |
	        V
	------------------
	| 5) onRemoved() |
	------------------