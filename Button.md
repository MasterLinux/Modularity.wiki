[... back ...](UI-Elements)
#### Attributes
* ***title*** -> {String} Title of the button
* ***type*** -> {String} Type and style class of the button (default: "Accept") ["Accept", "Alert", "Warning"]
* ***isEnabled*** -> {Boolean} Flag which indicates whether the button is enabled or disabled [default: true]
* ***icon*** -> {String} Path to the icon image
* ***onClick*** -> {OnClickHandler(Event e)} Click handler which is invoked on click or tap 

```XML
<!-- produce an alert button with icon -->
<publicize-button icon="/img/trash.png" type="Alert" title="Delete all data!" />
```
[... back ...](UI-Elements)