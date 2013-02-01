### Installing ElasticSearch

Setting up ElasticSearch varies by platform but it runs on just about anything. First you'll need to install Java. Recent versions of ES recommend Java 7. For now, we'll install it on Windows. 

* Download and install [Java 7](http://www.oracle.com/technetwork/java/javase/downloads/index.html) from Oracle. Once done, make sure to create a `JAVA_HOME` environment variable in your settings to point to your Java install directory. `C:\Program Files\Java\jre7` for example.
* [Rui Lopes](https://github.com/rgl) was nice enough to start producing ES install packages for Windows which makes the process very simple and even installs ES as a Windows Service. You can find the latest installers [here](http://ruilopes.com/elasticsearch-setup/).
* Assuming you install ElasticSearch into `c:\elasticsearch`, open a cmd window and cd to your `c:\elasticsearch\bin` folder.
* Next we'll install the _head plugin to we can have a nice gui interface into what's going on. From the folder you're currently in type: `plugin -install mobz/elasticsearch-head` This will automatically download and install the latest version of the elasticsearch-head plugin.
* From your services console, start the `elasticsearch` service.
* In a browser, navigate to `http://localhost:9200/_plugin/head/` to see the interface. If everything worked correctly, you'll see the name of your node (automatically chosen by ES) on the left and some tabs with various information available.

### Further Configuration
The default installation of ElasticSearch is quite usable but has some unfriendly defaults. I recommend this excellent [ElasticSearch Pre-flight Checklist](http://asquera.de/opensource/2012/11/25/elasticsearch-pre-flight-checklist/) post about customizing some basic settings which you can find in `c:\elasticsearch\config`

> Next, let's [create your first log index](https://github.com/jptoto/log4net.ElasticSearch/wiki/2-Creating-an-Index)