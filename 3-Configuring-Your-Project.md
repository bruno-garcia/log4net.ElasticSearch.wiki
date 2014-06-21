### Basic log4net Configuration

log4net Has a lot of configuration options. If you're unfamiliar with the details of setting up log4net, I recommend [this tutorial](http://www.codeproject.com/Articles/140911/log4net-Tutorial) for some background. We'll do a basic configuration for this example. It only takes a few steps.

### Project setup
* If you don't have an existing project, create a Console Application in Visual Studio and configure the runtime to .NET 4.5 or .NET 4.0 (at the time of this writing, client profile versions are not supported but are forthcoming.

### Installing from Nuget
* Go to references, right click and open "Manage Nuget packages". 
* Search the "Online" section for `log4net.ElasticSearch`. Searching on "elasticsearch" will only yield a few results, one of which will be log4net.ElasticSearch.
* Install the log4net.ElasticSearch package. You'll notice that the library depends on NEST which in depends on JSON.Net. JSON.Net is a popular library so version conflicts can sometimes occur between projects where libraries are not updated regularly.

### Editing AssemblyInfo.cs (for non ASP.NET Projects)
* Open your AssemblyInfo.cs file under Properties of your project and add:
1. `using log4net.Config;` to your usings
2. `[assembly: log4net.Config.XmlConfigurator(Watch = true)]` at the bottom with your other assembly attributes. This tells log4net to look for its configuration in your app.config file.

### Configuration for ASP.NET Projects
* If you're using an ASP.NET project, add `log4net.Config.XmlConfigurator.Configure();` to the `Application_Start()` method in your Global.asax file.

### Editing App.config or Web.config
* log4net has many configuration options. For now we'll stick with a basic configuration and you can derive more information in the tutorial mentioned earlier.
* Use the [App.config.sample](https://github.com/jptoto/log4net.ElasticSearch/blob/master/scripts/App.config.sample) included with the repo to setup your app.config file. If you've already got some declarations in your configuration, add the log4net appender information accordingly.
* In order to have a new log index created daily, add `rolling=true` to the connection string as shown in the App.config.sample example file.

### Connection Strings
log4net.ElasticSearch uses connection string formats similar to regular database connection strings. In fact you can specify a different one for each appender you add. The format:
`<connectionString value="Server=localhost;Index=log;Port=9200"/>` needs to be followed for all connection strings. Server, Index, and Port are required fields.

### Log a message
* In your main() program, add the log4net and log4net.ElasticSearch usings in your class.
* Declare a new log instance accordingly in your main method:
`private static readonly ILog _log = LogManager.GetLogger(typeof(Program));`
* Log a message as such: `_log.Info("console test");`

You can download a [simple example](https://github.com/jptoto/log4net.ElasticSearch.Sample) which is a full implementation of what was described above.

> Next: [Searching on error messages](https://github.com/jptoto/log4net.ElasticSearch/wiki/4-Searching-Errors)