I had a rollup that was created in an old cluster.  Our production system was moved to a newer bigger cluster and data was sent to both for a period of time.  I wanted to move my rollup data from the old cluster to the new one.  Here is how I did it.

### Export the data with a curl command:

I built a query in the Kairos UI that got the data I needed.  I saved the query to a file and then used the following script to download the entire results to a file:

    #!/bin/bash
    
    host=localhost:8080
    
    if [[ $1 == *gz ]]
    then
    	contentType='application/gzip'
    else
    	contentType='application/json'
    fi
    
    curl --data-binary @$1 --header "Content-Type: $contentType" http://$host/api/v1/datapoints/query

### Convert the results to an insert:
This is the fun part.  I used jq the linux command line tool for manipulating json.  I created the following script that will take any query results and turn it into an insert

    jq '[.queries[].results[] | {name: .name, tags: (.tags | to_entries | map(select((.value | length)  == 1)) | map({(.key): .value[0]}) | add), datapoints: .values}]'

Basically any tag that you group by will be sent back in with the data.  

### Upload the new json:
I then used the following script to upload the new json:

    #!/bin/bash
    
    host=http://localhost:8080
    
    if [[ $1 == *gz ]]
    then
    	contentType='application/gzip'
    else
    	contentType='application/json'
    fi
    
    curl --data-binary @$1 --header "Content-Type: $contentType" $host/api/v1/datapoints

This was really swell except the data I exported was double data but was interpreted as long when I inserted it into the new system.  I deleted the data and modified my jq script to force the data type as double:

    jq '[.queries[].results[] | {name: .name, tags: (.tags | to_entries | map(select((.value | length)  == 1)) | map({(.key): .value[0]}) | add), datapoints: .values, type: "double"}]'
