Ganglia Configuration 
=====================

To view the current Ganglia installation and configuration
documentation, use the following links:

[Ganglia 3.1.2 Installation and
Configuration](https://web.archive.org/web/20140317172406/http://sourceforge.net/apps/trac/ganglia/wiki/Ganglia%203.1.x%20Installation%20and%20Configuration)
\
 [Gmond 3.1.2 General
Configuration](https://web.archive.org/web/20140203155437/http://sourceforge.net/apps/trac/ganglia/wiki/Gmond%203.1.x%20General%20Configuration)

[Ganglia 3.0.7 Installation and
Configuration](https://web.archive.org/web/20140209112108/http://sourceforge.net/apps/trac/ganglia/wiki/Ganglia%203.0.x%20Installation%20and%20Configuration)
\
 [Gmond 3.0.7 General
Configuration](https://web.archive.org/web/20140203155437/http://sourceforge.net/apps/trac/ganglia/wiki/Gmond%203.0.x%20General%20Configuration)

Gmond 
-----

The general configuration directives that are required to configure
gmond are defined in the man page for gmond.conf(5). The configuration
format changed between 2.5.7 and 3.0.0 and therefore if you are looking
at upgrading from that version you'll be interested in using the
conversion feature from gmond which is accesible using the "-r" option.

Gmond was able to run without a configuration file until 3.1.0 which
otherwise will load its configuration parameters from /etc/gmond.conf.
Starting with 3.1.0 the configuration has been moved to
/etc/ganglia/gmond.conf.

Gmond 3.1 configuration directives and differences between a 3.0 and 3.1
configuration file, are documented on the [Gmond 3.1
configuration](https://web.archive.org/web/20140203155437/http://sourceforge.net/apps/trac/ganglia/wiki/Gmond%203.1%20configuration)
page.

Ganglia Installation Guides for specific OSes 
---------------------------------------------

-   [Mac OS
    X](http://www.deanspot.org/content/compiling-ganglia-gmond-and-gmetad-osx-105)
    -   [Homebrew
        recipe](https://github.com/mxcl/homebrew/blob/master/Library/Formula/ganglia.rb)
-   Amazon EC2
    -   [http://blog.kenweiner.com/2010/10/monitor-hbase-hadoop-with-ganglia-on.html](http://blog.kenweiner.com/2010/10/monitor-hbase-hadoop-with-ganglia-on.html)
    -   [http://www.cultofgary.com/2008/10/16/ec2-and-ganglia](http://www.cultofgary.com/2008/10/16/ec2-and-ganglia)
-   Windows HPC Server 2008
    -   [http://blogs.fau.de/johanneshabich/2009/04/29/ganglia-3-1-2-for-windows-hpc2008/](http://blogs.fau.de/johanneshabich/2009/04/29/ganglia-3-1-2-for-windows-hpc2008/)
    -   [http://blogs.fau.de/johanneshabich/2009/10/05/ganglia-3-1-2-running-as-as-a-service-after-all/](http://blogs.fau.de/johanneshabich/2009/10/05/ganglia-3-1-2-running-as-as-a-service-after-all/)

Integrating Ganglia with other software 
---------------------------------------

-   [Scaling Ganglia with
    rrdcached](https://web.archive.org/web/20140203155437/http://sourceforge.net/apps/trac/ganglia/wiki/rrdcached_integration)
-   [Monitoring
    Hadoop](http://wiki.apache.org/hadoop/GangliaMetrics)
-   [Using sFlow-HOST
    agents](http://host-sflow.sourceforge.net/documentation.php)
    (in development, will be released with 3.2.0)
