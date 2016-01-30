> THIS IS IMPORTANT

Because log4net.ElasticSearch inherits from the `BufferingAppenderSkeleton` class, there is a potential "gotcha" that will reduce performance, potentially drastically, in a high volume application. 

`BufferingAppenderSkeleton` stores messages in a buffer before flushing them to the target, in this case Elasticsearch. However, since the messages can sit in the buffer for an unspecified amount of time, some of the field data is considered "volatile" and could potentially change and become inaccurate before the buffer is flushed. For each call, a `FixVolatileData()` method is called which confirms the current identity of the computer, thread name, etc. This is a _very_ expensive operation and can drastically slow down performance of your application.

If you don't need the data that is corrected by the `FixVolatileData()` method, you can have log4net ignore it in your appender configuration by adding:

```xml
<Fix value="0"/> <!-- Set Fix flag to NONE -->
```

That setting will tell log4net not to "fix" any of the volatile data thereby speeding up operations (if they've slowed down for you). Your final appender configuration may look like this:

```xml
<appender name="ElasticSearchAppender" type="log4net.ElasticSearch.ElasticSearchAppender, log4net.ElasticSearch">
    <layout type="log4net.Layout.PatternLayout,log4net">
        <param name="ConversionPattern" value="%d{ABSOLUTE} %-5p %c{1}:%L - %m%n" />
    </layout>
    <connectionString value="Server=localhost;Index=log;"/>
    <bufferSize value="0" />
    <Fix value="0"/>
</appender>
```

This issue isn't documented very well in log4net but for a complete explanation of the options and solutions, please see [this excellent StackOverflow post](https://stackoverflow.com/questions/11319319/log4net-bufferingforwardingappender-performance-issue/11351400#11351400). It details how you may try adding _some_ of the fixed data back in if you need it if it doesn't affect performance.
