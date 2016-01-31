Adding custom data to your messages is easy if you log messages with an `Exception` class or a custom class that inherits from `Exception`.

If you log messages using the method signature:

```c#
_log.Error("System Error", new Exception("Something terrible happened."));
```

it will cause the `Exception{}` array to be populated in the Elasticsearch document. Since `Exception` has a built in `Data` property which is a dictionary that can be added to, you can create an `Exception` instance and add custom properties to the dictionary:

```c#
// Log an exception object with custom fields in the Data property
Exception newException = new Exception("There was a system error");
newException.Data.Add("CustomProperty", "CustomPropertyValue");
newException.Data.Add("SystemUserID", "User43");

_log.Error("Something broke.", newException);
```

You can see this example in action in the [sample application.](https://github.com/jptoto/log4net.ES.Example)