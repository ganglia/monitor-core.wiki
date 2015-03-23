![](https://raw.githubusercontent.com/wiki/ganglia/monitor-core/logo_small.jpg)

# About Ganglia 

Ganglia is a scalable distributed monitoring system for high-performance computing systems such as clusters and Grids. It is based on a hierarchical design targeted at federations of clusters. It leverages widely used technologies such as XML for data representation, XDR for compact, portable data transport, and RRDtool for data storage and visualization. It uses carefully engineered data structures and algorithms to achieve very low per-node overheads and high concurrency. The implementation is robust, has been ported to an extensive set of operating systems and processor architectures, and is currently in use on thousands of clusters around the world. It has been used to link clusters across university campuses and around the world and can scale to handle clusters with thousands of nodes.

Ganglia is an open-source project that grew out of the **University of California, Berkeley** [Millennium Project](http://www.millennium.berkeley.edu/) which was initially funded in large part by the [National Partnership for Advanced Computational Infrastructure](http://www.npaci.edu/) (NPACI)  and [National Science Foundation](http://www.nsf.gov/) RI Award EIA-9802069. NPACI is funded by the [National Science Foundation](http://www.nsf.gov/) and strives to advance science by creating a ubiquitous, continuous, and pervasive national computational infrastructure: the Grid. Current support comes from [Planet Lab](http://www.planet-lab.org/): an open platform for developing, deploying, and accessing planetary-scale services.

 * [Ganglia Quick Start](Ganglia-Quick-Start)
 * [Ganglia Installation and Configuration](Ganglia-Configuration)
 * [Current Release Notes](Release-Notes)
 * [Ganglia FAQs](FAQ)
 * [Wish List](Ganglia-Wish-List)
 * Extending Gmond metric collection
    * Gmetric
       * [Spoofing](Gmetric Spoofing)
    * Gmond metric modules (3.1+)
       * [Python](Ganglia-GMond-Python-Modules)
       * [C](Ganglia-GMond-C-Modules)
    * Alternative data sources
       * [Host sFlow](Importing-sFlow-Counter-Sampling-Data)
 * Web Frontend
    * [Supported GET variables Web](Web-GET-Vars)
    * [Extending the PHP code](Extend-Web)
    * [Web "2.0" Documentation](Ganglia-Web-2)
    * [Overlay Events and Events Timeline](Events)
 * Nagios integration
    * [Integrating Nagios with Ganglia](Ganglia-Nagios-Integration)
 * [Documents and Other References](Ganglia-Documents)
 * [How the Project Works](How-the-Project-Works)
 * [How to Participate](Ganglia-Participate)
 * [Project Administration](Ganglia-Project)
