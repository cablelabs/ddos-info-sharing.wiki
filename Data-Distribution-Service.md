The Data Distribution service is how users access data about offending IP addresses on their own network.

To download data from the data distribution service, do a GET request to this URI:

https://dis-demo2.cablelabs.com/api/v1/data_distribution_resource/?username=XXX&api_key=YYY

As with the ingest service, replace XXX and YYY with your username and password, respectively. The output will conform to the [data distribution output schema](https://github.com/cablelabs/ddos-info-sharing/blob/master/schemas/json/Data%20Distribution%20Output%20Schema.json). An example of output can be viewed [here](https://github.com/cablelabs/ddos-info-sharing/blob/master/schemas/examples/Data%20Distribution%20Output%20Sample.json). This URI also takes other parameters:

* limit: The maximum number of entries in the output. Default is 20 if no value is set. I believe “limit” can also be set for a GET request to the ingest service (when viewing data you submitted).
* modifiedSince: This takes either an RFC 3339 formatted datetime string, or a string of the form “YYYY-MM-DD”, and all entries earlier than this date are excluded from the output.
* sortBy: This takes in a field name (one of the top-level fields of the output schema), and sorts the output on that field.
* sortOrder: This determines whether to sort in ascending or descending order. Set it to “asc” to sort in ascending order. Otherwise, when “sortBy” is set, it will sort in descending order.
