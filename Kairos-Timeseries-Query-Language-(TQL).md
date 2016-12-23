## Requirements:
1. It must be extendable - ability to add aggregators that can take parameters.  This also includes the possibility of sub query systems, keys that are searched using solr or ES, need to be able to handle those languages almost as an embedded parameter.

## Select Syntax:
`SELECT [<type_expr>] FROM [series_expr] BETWEEN time_expr, time_expr [LIMIT [FIRST|LAST] <number>] [ALIGN_SAMPLING=<TRUE|FALSE>] [CACHE_TIME=<number_of_seconds>] [| aggregation_expr [| ...]]`

###### type_expr:
This is the type of data to return, to get all text you specify 'text', to get numeric values you specify 'number'.  eg: text, number, long, etc.

###### aggregation_expr:
I'm thinking something like this: `'sum(1d)'`

###### condition_expr:
This is where you limit based on tags and tag values so `'tag = val'`
Maybe if solr is in the mix it would look like `solr('bla bla bla')`  (not sure what bla does but it is cool in solr)

###### series_expr:
This contains the name of the metric and an optional tag condition.
`(series_name1 [WHERE <condition_expr>]) [[,<series_expr>] [,...]`

###### time_expr:
* relative: e.g. `5d ago`, `1m ago` 
* absolute: unix_milliseconds, formatted datetime
* special: `now` (for query end time) 

### Considerations:
ORDER BY - Default would be to order by time ASC, DESC. The other possibility is to order by value.

### Examples:
`SELECT number FROM (collectd.load WHERE 'host = kairos01') BETWEEN 1d, now ALIGN_SAMPLING=true | sum(1m) | avg(1d)`