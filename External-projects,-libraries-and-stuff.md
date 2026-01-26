Page for keeping track of all the external libraries, plugins and integrations created to support or enhance KairosDB

### KairosDB Plugins
* [Carbon protocol plugin for KairosDB](https://github.com/kairosdb/kairos-carbon)
* [Kafka reader - reads metrics from a kafka queue](https://github.com/brianhks/kairos-kafka)
* [RabbitMQ reader - reads from RabbitMQ](https://github.com/hugocore/kairosdb-rabbitmq)
* [RabbitMQ reader #2](https://github.com/FrEaKmAn/kairosdb-rabbitmq)
* [Trident KairosDB State - Trident State Implementation for KairosDB](https://github.com/BrightTag/trident-kairosdb) and [trident-kairosdb-plugin - KairosDB Plugin for Storm-Trident Custom Data Types](https://github.com/BrightTag/trident-kairosdb-plugin)
* [Riemann protobuf input for KairosDB](https://github.com/csm/kairosdb-riemann-input)

### Alternative Backends
* [Scylla](https://www.scylladb.com) - Fast Cassandra implementation in C that efficiently uses processing power of large multi core machines.
* [YugabyteDB](https://www.yugabyte.com) - If you took the best of Cassandra and merged it with the best of HBase that is what you get with YugabyteDB.  Api compatible with Cassandra and Redis.
* [Elassandra](https://github.com/strapdata/elassandra) - Elastic search indexes built into Cassandra.


### Client Libraries
* [Yammer metrics library plugin for KairosDB](https://github.com/tomvandenberge/metrics-kairosdb)
* [Python client old - seems abandond](https://github.com/pcn/pyKairosDB)
* [Python client new](https://github.com/FrEaKmAn/kairosdb-python-client)
* [Java Client](https://github.com/proofpoint/kairosdb-client)
* [metrics-kairosdb](https://github.com/burtonator/metrics-kairosdb)
* [node.js KairosDB client](https://www.npmjs.com/package/kairosdb)
* [PHP Client](https://github.com/danibrutal/KairosDB-Client)
* [Client examples in Python](https://github.com/paladini/kairosdb-examples-python)
* [Golang client](https://github.com/ajityagaty/go-kairosdb)

### Collector Libraries
* [TCollector - collects system stats](https://github.com/OpenTSDB/tcollector) - uses telnet protocol
* [Collectd plugin for KairosDB](https://github.com/gregdurham/collectd-kairosdb) - uses telnet or http protocol
* [Collectd write_http plugin](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_write_http) - supports a Kairos format
* [Metrics plugin](https://github.com/spinn3r/metrics-kairosdb) - send data from the Metrics Java Library to KairosDB
* [Fullerite](https://github.com/Yelp/fullerite) - System metric collection framework, built in Kairos support

### Visualization Tools
* [Grafana](http://grafana.org/) - A plugin for KairosDB exists (see below)
* [KairosDB datasource for Grafana dashboard](https://github.com/Kratos-ISE/grafana-kairosdb-datasource-plugin) - combine the awesome Grafana dashboard with the power of KairosDB
* [Cubism.js](http://square.github.io/cubism/)
* [facette.io](http://facette.io/) - A connector for KairosDB exists
* [Keen dashboard templates](http://keen.github.io/dashboards/)
* [Dygraphs](http://dygraphs.com/)


### Business Intelligence & Reporting
* [KairosDB datasource plugin for BIRT business Intelligence & reporting tool](https://github.com/Kratos-ISE/birt-kairosdb-datasource-plugin) - use data from KairosDB within regular BI reports and executive dashboards. It includes parametrized time range (in natural language thanks to natty) and tags.  


### Papers about KairosDB
* [Scalability and robustness of TS databases](http://www.koziolek.de/docs/Goldschmidt2014-IEEE-CLOUD-preprint.pdf), T. Goldschmidt et al.
* [The Automation Cloud](http://fg-arc.gi.de/fileadmin/architekturen2014/Goldschmidt_-_The_Automation_Cloud.pdf) - Presentation related to the paper by T. Goldschmidt
* [OPENSDM – AN OPEN SENSOR DATA MANAGEMENT TOOL](https://www.conftool.pro/hic2014/index.php/HIC2014-1494.pdf?page=downloadPaper&filename=HIC2014-1494.pdf&form_id=1494)
* [Redefining Power Distribution](http://radar.oreilly.com/2015/03/redefining-power-distribution-using-big-data.html?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+oreilly%2Fradar%2Fatom+%28O%27Reilly+Radar%29) - Doesn't mention KairosDB in the text but the diagram shows Kairos being used.

### External projects that don't fit anywhere else
* [tscached](https://github.com/zachm/tscached) - A kick butt cache that sits in front of KiarosDB, makes dashboards load 10 - 100 times faster.  [Presentation done at SF Python user group](https://www.youtube.com/watch?v=JkQM90qCsXA)
* [ZMon](https://docs.zmon.io/en/latest/intro.html) - A monitor alerting infrastructure build around KairosDB.
* [Time Window Compaction Strategy](https://github.com/jeffjirsa/twcs) - Looks like a better strategy for compacting Kairos data.
* [SASI](http://www.doanduyhai.com/blog/?p=2058#what_is_sasi) - Extension for Cassandra that indexes SSTables.
* [Stratio cassandra-lucene-index](https://github.com/Stratio/cassandra-lucene-index) - Plugin for Cassandra that enables lucene indexes on tables.
* [Metric aware kairos proxy](https://github.com/iudeen/kairosdb-proxy) - A rust proxy that is aware of metrics and can route to different KairosDB backends accordingly.