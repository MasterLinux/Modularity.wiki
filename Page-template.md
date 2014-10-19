A page template supports two XML tags the `vertical`and the `horizontal` tag which can be used to define the orientation of all containing children (fragments).

So you can easily define different page layouts.

```xml
<?xml version="1.0"?>
<vertical>
  <header/> <!-- represents a fragment called header -->
  <horizontal>
    <navigation/>
    <content/>
  </horizontal>
</vertical>
```

Which renders to:

```html
<div id="page_0" class="page vertical">
  <div id="header_0"/>
  <div class="horizontal">
    <div id="navigation_0"/>
    <div id="content_0"/>
  </div>
</div>
```

In addition each child (fragment) has its own name which must be unique in its template. In our example we have three children named *header*, *navigation* and *content*. 

#Attributes
There are some reserved keywords which can be used to configure fragments. So the size of a fragment can be defined by using `height`, `width` or `weight`. The height and width attribute is used to set the size in `px` the weight attribute can be used to define a size in `%`. If a fragment is placed inside a vertical tag weight defines the height, if it is placed inside a horizontal tag it defines the width.

More over the `orientation` attribute can be used to define the orientation of each module contained in this fragment. It allows the following values `vertical` and `horizontal`. The default orientation is vertical.

```xml
<vertical>
  <header height="20px" orientation="horizontal"/>
  <horizontal>
    <navigation weight="20"/>
    <content/>
  </horizontal>
</vertical>
```