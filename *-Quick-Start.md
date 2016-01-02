### Quick Start

This quick start assumes you've already got [Elasticsearch](https://www.elastic.co/products/elasticsearch) installed on your local computer or network.

log4net has a lot of configuration options and you should read the [full documentation](http://logging.apache.org/log4net/release/manual/configuration.html) at the log4net site. Below will cover what you need to get started using log4net.ElasticSearch today.

Start by creating a .NET project and open the App.config file. Modify it like the example below. (For ASP.NET projects, modify the web.config instead) Be sure to add the new `<configSection>` first, just below the opening `<configuration>` tag.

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

Open the AssemblyInfo.