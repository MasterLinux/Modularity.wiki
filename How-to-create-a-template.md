##One way binding
```html
<div data-mod="{{#set title}}"></div>
```

##Two way binding
To bind a property the `#bind` placeholder is used and as first argument the name of the property to bind. 

```html
<div>Address: <span data-mod="{{#bind title}}"></span></div>
```

As you can see the `@TemplateProperty` is used to declare a class member as template property. It updates the template automatically whenever the value is changed.

```dart
@Module("1.0.0")
class TestModule {

  @TemplateProperty(name: "title")
  Property<String> address = new Property<String>.withValue("Initial address");

  void updateTitle() {
    //updates the template automatically
    address.value = "New address"
  }
}
```

##Event binding
```html
<div data-mod="{{#event:click showDialog}}">Click me!</div>
```

```dart
@Module("1.0.0")
class TestModule {

  @EventHandler(name: "showDialog")
  void showInfoDialog() {
    //open dialog
  }
}
```
##Loops
```html
<ul data-mod="{{#each item #in items}}">
  <li data-mod="{{#set item.title}}"></li>
</ul>
```

##Conditions
```html
<div data-mod="{{#if hasTitle #set title}}"></div>
<div data-mod="{{#else}}">No title</div>
```

```html
<div data-mod="{{#switch titleType}}">
  <div data-mod="{{#case TYPE_TITLE #set title}}"></div>
  <div data-mod="{{#case TYPE_SUBTITLE #set subtitle}}"></div>
  <div data-mod="{{#default}}">No title</div>
</div>

```