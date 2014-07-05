##One way binding
```html
<div data-mod="{{#set title}}"></div>
```

##Two way binding
```html
<div data-mod="{{#bind title}}"></div>
```

```dart
@Module("1.0.0")
class TestModule {

  @TemplateProperty
  Property<String> title = "Initial title";

  void updateTitle() {
    //updates the template automatically
    title = "New title"
  }
}
```

##Event binding
```html
<div data-mod="{{#event:click showDialog}}">Click me!</div>
```

##Loops
```html
<ul data-mod="{{#each item #in items}}">
	<li data-mod="{{#set item.title}}"></li>
</ul>
```

##Conditions
```html
<div data-mod="{{#if isVisible}}">
	<div data-mod="{{#set title}}"></div>
</div>
```