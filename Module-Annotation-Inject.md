#Description
The **@Inject** annotation is used to inject a specific framework module like the *Navigator* or a custom one. If the module does not exist an `ModuleIsMissingException` is thrown. 

#Example
```dart
@Inject("Navigator")
Navigator _navigator;
```

Instead of using `@Inject` to inject the *Navigator* or other standard framework modules it is possible to use shortcut annotations provided by this framework, like 
```dart
@Navigator
Navigator _navigator;
```  