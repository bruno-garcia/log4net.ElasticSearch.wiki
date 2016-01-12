Setting up a .NET project to work with log4net.ElasticSearch isn't much different than setting up any other log4net appender. Most of the differences are in the appender settings.

If you haven't already, create a project in Visual Studio (or whatever IDE/editor you're using). log4net.ElasticSearch supports .NET 4.0 and later so you'll need to use a recent version of the .NET framework. For this example, let's say you've created a Windows Console project.

First thing's first. In order to log messages using log4net, you'll have to install it which is easily done via Nuget. Since we also want to install the log4net.ElasticSearch adapter, we can install that and it will automatically install lo4net as a dependency. Right-click the References section and click on "Manage Nuget Packages". In the dialog, UI, search for "log4net.ElasticSearch" and click install. This will automatically install log4net as well.

If all goes well, you should now have log4net and log4net.ElasticSearch installed in your references.