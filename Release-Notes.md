# Version 4.0.0 (Release date 2012-01-20)

* Web UI has been updated to the new Ganglia Web UI
* metric names are sanitized to avoid breaking gmetad/UI when characters such as <, > are supplied. Those are now replaced with underscores
* gmetad supports sending metrics to graphite. Uncomment proper section of gmetad.conf to enable
* Default RRD resolution changed. It affects only newly created RRDs. To change to old behavior please modify the RRA field in gmetad.conf
* Number of Python modules from Ganglia gmond_python_modules repository have been included such as disk statistics, individual interface statistics. Most of the modules are disabled. To enable rename the files in /etc/ganglia/conf.d.
* sFlow has been enhanced to support Virtual machine pool/Java VM/Memcache metrics
