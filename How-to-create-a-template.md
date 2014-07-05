
##One way binding
```
<div data-mod="{{#set title}}"></div>
```

##Two way binding
```
<div data-mod="{{#bind title}}"></div>
```

##Event binding
```
<div data-mod="{{#event:click showDialog}}">Click me!</div>
```

##Loops
```
<ul data-mod="{{#each item #in items}}">
	<li data-mod={{#set item.title}}></li>
</ul>
```

##Conditions
```
<div data-mod="{{#if isVisible}}">
	<div data-mod={{#set title}}></div>
</div>
```