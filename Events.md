Overlay events and events timeline is a feature added starting in
Ganglia Web 2.1.0. It allows you to add vertical lines in the timeline
to denote "events" e.g. "DB export", "Deployment" etc. It is a great way
to add context to graphs. For example events timeline in this graph
gives us immediate context to why is the load on the machine elevated.

![](http://ganglia.info/wp-content/uploads/events_timeline_1.png)

Another way to display this info is this way

![](http://ganglia.info/wp-content/uploads/events.png)

Configuration 
=============

Events are turned on by default. To disable them you will need to set
following value in conf.php

``` {.wiki}
$conf['overlay_events'] = false;
```

There are couple other options you can tune if you desire.

Type of line used to denote events.

``` {.wiki}
$conf['overlay_events_line_type']  "dashed" (default) or "solid"
```

What is the provider used to provide events. Currently only JSON files
supported

``` {.wiki}
$conf['overlay_events_provider'] = "json";
```

Where is the Overlay events file stored. Defaults to
/var/lib/ganglia/conf/events.json.

``` {.wiki}
$conf['overlay_events_file'] defaults to $conf['conf_dir'] . "/events.json";
```

For event shading. Value in hex, 'FF' = 100% opaque. The \_shade\_ value
should be less than \_tick\_

``` {.wiki}
$conf['overlay_events_tick_alpha']  = '30';
$conf['overlay_events_shade_alpha'] = '50';
```

Events File 
===========

At this time the only way to provide events to Ganglia is using a JSON
array. There

<table>
<tr>
<th>Key</th><th>Value</th>
</tr>
<tr>
<td>event\_id</td>
<td>Unique id of an event. This is currently optional. Needed if you want to delete or edit events through the API</td>
</tr>
<tr>
<td>start\_time</td>
<td>Start time of an event. It can be either "now" or anything else parseable by PHP's strtotime function e.g. 2011-05-23 20:11:11</td>
</tr>
<tr>
<td>end\_time</td>
<td>End time of an event. Same format as start time. This is an optional value</td>
</tr>
<tr>
<td>summary</td>
<td>This is a short title that will show up in the graph legend. We suggest you keep it short in order not to crowd out the legend</td>
</tr>
<tr>
<td>description</td>
<td>A more verbose description of an event (optional). This will not show up in the legend however will show up in the Events Tab.</td>
</tr>
<tr>
<td>grid</td>
<td>Grid this event applies to. Currently not used. Defaults to "\*"</td>
</tr>
<tr>
<td>cluster</td>
<td>Cluster this event applies to. Currently not used. Defaults to "\*"</td>
</tr>
<tr>
<td>host\_regex</td>
<td> Host regular expression that this event applies to e.g. you can say (host1|host3|host5)</td>
</tr>
</table>

Example JSON

``` {.wiki}
[
 {"event_id":"1234",
 "start_time":1308496361,
 "end_time":1308496961,
 "summary":"DB Backup",
 "description":"Prod daily db backup",
 "grid":"*",
 "cluster":"*",
 "host_regex":"centos1"},
 {event_id:"2345",
 "start_time":1308497211,
 "summary":"FS cleanup",
 "grid":"*",
 "cluster":"*",
 "host_regex":"centos1"}
]
```

API 
===

You can manipulate Events using the API. Currently only three actions
are supported: 'add', 'remove', and 'edit' events. We are working on
adding new ones. Possible keys you can use are identical to the ones
specified in the events file e.g. start\_time, end\_time, summary etc.
The only addition is following

<table>
<tr>
<th>Key</th><th>Value</th>
</tr>
<tr>
<td>action</td>
<td>API action. It can be 'add' to add a new event, 'edit' to edit, 'remove' or 'delete' to remove an event</td>
</tr>
</table>

URL for the Events API is

``` {.wiki}
http://yourgangliahost/ganglia/api/events.php
```

Examples 
--------

To add an event from your cron job simply execute a command like this

``` {.wiki}
wget -O /dev/null -q "http://mygangliahost.com/ganglia/api/events.php?action=add&start_time=now&summary=Prod DB Backup&host_regex=db02"
```

API will return a JSON encoded status message with either

status = ok or status = error

If you are adding an event you will also get the *event\_id* of the
event that was just added in case you want to edit it later e.g. to add
an end\_time.
