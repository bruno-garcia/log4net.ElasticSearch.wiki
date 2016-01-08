### Quick Start

This quick start assumes you've already got [Elasticsearch](https://www.elastic.co/products/elasticsearch) installed on your local computer or network.

[log4net](https://logging.apache.org/log4net/) has a lot of configuration options and you should read the [full documentation](http://logging.apache.org/log4net/release/manual/configuration.html) at the [log4net site](https://logging.apache.org/log4net/). Below will cover what you need to get started using log4net.ElasticSearch today.

### Get Started
Start by creating a .NET project and open the `app.config` file. Modify it like the example below. (For ASP.NET projects, modify the web.config instead) Be sure to add the new `<configSection>` first, just below the opening `<configuration>` tag.

    <?xml version="1.0"?>
    <configuration>
        <configSections>
            <section name="log4net" type="log4net.Config.Log4NetConfigurationSectionHandler, log4net" />
        </configSections>
        <startup>
            <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.0"/>
        </startup>
        <log4net>
            <appender name="ElasticSearchAppender" type="log4net.ElasticSearch.ElasticSearchAppender, log4net.ElasticSearch">
            <!-- for .NET 40 <appender name="ElasticSearchAppender" type="log4net.ElasticSearch.ElasticSearchAppender, log4net.ElasticSearch.Net40">-->
                <layout type="log4net.Layout.PatternLayout,log4net">
                    <param name="ConversionPattern" value="%d{ABSOLUTE} %-5p %c{1}:%L - %m%n" />
                </layout>
                <connectionString value="Scheme=https;User=username;Pwd=password;Server=localhost;Index=log;Port=9200;rolling=true"/>
                <lossy value="false" />
                <evaluator type="log4net.Core.LevelEvaluator">
                        <threshold value="ALL" />
                </evaluator>
                <bufferSize value="100" />
            </appender>
            <root>
                <level value="ALL"/>
                <appender-ref ref="ElasticSearchAppender" />
            </root>
        </log4net>
    </configuration>

Modify the `<connectionString>` node to match the server location/IP of your Elasticsearch server.

### Modify AssemblyInfo.cs
Open the AssemblyInfo.cs file under the project properties and add this line at the end:
`[assembly: log4net.Config.XmlConfigurator(Watch = true)]`

### For ASP.NET Projects
For ASP.NET projects, in either `ApplicationStart()` or other startup task class method, add:
`log4net.Config.XmlConfigurator.Configure();`

### Install log4net.ElasticSearch
Next we'll need to install the log4net.ElasticSearch Nuget package. Open your package manager console or the Nuget UI and install the package. Installing log4net.ElasticSearch will automatically install log4net as a dependency. 

`Install-Package log4net.ElasticSearch`

### Get Logging
Now that you've got log4net.ElasticSearch installed, you should be able to log your first message. Modify the Program.cs file accordingly:

	using log4net;

	namespace ConsoleApplication1
	{
	    class Program
	    {
	        private static readonly ILog _log = LogManager.GetLogger(typeof(Program));

	        static void Main(string[] args)
	        {
	            _log.Error("kaboom!", new ApplicationException("shit went down and it wasn't good"));
	        }
	    }
	}

It is not strictly required to setup an index on Elasticsearch ahead of time, one will be created automatically when you log messages to the server. Index and template creation are covered in the documentation.