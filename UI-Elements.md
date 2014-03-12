##Buttons
####Types
* ***Accept*** -> Default button
* ***Alert*** -> Red button for critical actions
* ***Warning*** -> Yellow button for not so critical actions ;)

####Attributes
* ***title*** -> {String} Title of the button
* ***type*** -> {String} Type of the button [default: "Accept"]
* ***isEnabled*** -> {Boolean} Flag which indicates whether the button is enabled or disabled [default: true]
* ***icon*** -> {String} Path to the icon image
* ***onClick*** -> {OnClickHandler(Event e)} Click handler which is invoked on click or tap 

```XML
<!-- produce an accept button -->
<publicize-button title="Click me!" />

<!-- produce a disbaled accept button -->
<publicize-button isEnabled="false" title="Click me!" />

<!-- produce an alert button -->
<publicize-button type="Alert" title="Delete all data!" />

<!-- produce an alert button with icon -->
<publicize-button icon="/img/trash.png" type="Alert" title="Delete all data!" />
```