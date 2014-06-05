## Requirements:
1. It must be extendable - ability to add aggregators that can take parameters.  This also includes the possibility of sub query systems, keys that are searched using solr or ES, need to be able to handle those languages almost as an embedded parameter.

## Select Syntax:
`SELECT [ <aggregation_expr1> [,<aggregation_expr2> [,...]] ] FROM series_name1 [,<series_name2> [,...] [ WHERE <condition_expr> ] [ GROUP BY <group_expr> ] BETWEEN time_expr[, time_expr] [ LIMIT [FIRST|LAST] <number>] [ALIGN_TT=<TRUE|FALSE>] [CACHE_TIME=<number_of_seconds>]`

###### aggregation_expr:
I'm thinking something like this: `'sum(1d)|avg(1w)'`

###### condition_expr:
This is where you limit based on tags and tag values so `'tag = val'`
Maybe if solr is in the mix it would look like `solr('bla bla bla')`  (not sure what bla does but it is cool in solr)

###### time_expr:
relative: e.g. 5d ago, 1m ago 
absolute: unix_milliseconds, formatted datetime

### Considerations:
ORDER BY - Default would be to order by time ASC, DESC. The other possibility is to order by value.
