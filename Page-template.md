A page template supports two XML tags the `vertical`and the `horizontal` tag which can be used to define the orientation of all containing children.

So you can easily define different page layouts.

```xml
<vertical>
  <header/>
  <horizontal>
    <navigation/>
    <content/>
  </horizontal>
</vertical>
```

In addition each child has its own name which must be unique in its template. In our example we have three children named *header*, *navigation* and *content*. 

```xml
<vertical>
  <header weight="20px"/>
  <horizontal>
    <navigation weight="20%" />
    <content/>
  </horizontal>
</vertical>
```