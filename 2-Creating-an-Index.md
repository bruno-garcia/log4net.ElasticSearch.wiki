### Creating your log index

There are a lot of options and theory for creating ElasticSearch indexes but for now we'll create a basic one to get started.

* If you haven't cloned the log4net.ElasticSearch repo, download the [create-log-index.bat](https://github.com/jptoto/log4net.ElasticSearch/blob/master/scripts/create-log-index.bat) file and [log-index-spec.json](https://github.com/jptoto/log4net.ElasticSearch/blob/master/scripts/log-index-spec.json) file into a local folder on your computer.
* By running the .bat file, an index called "log" will be created on your local ElasticSearch instance. You can see the instance by hitting the "refresh" button on the elasticsearch-head plugin gui.
* ElasticSearch is "multi-tenant" which means it can search across one or many indices at once. You may consider making an index for each application, module, or environment you're monitoring such as "log_production", "log_staging", etc. For now, we'll just write everything to the "log" index.

> Next [Configuring your project](https://github.com/jptoto/log4net.ElasticSearch/wiki/3-Configuring-Your-Project)