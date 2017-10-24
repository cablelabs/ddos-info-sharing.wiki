The Data Ingest service provides a way for users upload attack data to the servers.

To upload data, create a JSON packet that conforms to the [data ingester payload schema](https://github.com/cablelabs/ddos-info-sharing/blob/master/schemas/json/Data%20Ingester%20Payload%20Schema.json), then send the packet through a POST request to the following URI:

https://dis-demo2.cablelabs.com/api/v1/data_ingester_resource/?username=XXX&api_key=YYY

Replace XXX and YYY with your username and API key, respectively. To get the API key, login to the web interface, click on the gear icon in the upper-left corner, click on “My CRITs”, click the tab “My API Keys”, and click the button “View Key” on the line with your default key.

You can also do a GET request to this URI in order to view data you’ve submitted so far.

Note that each item in the "ingestData" field of the JSON packet gets saved as an individual "Event" on the server. This means all data in a given item will appear in one Event through the web interface, and will appear in a single item in the "events" field for the corresponding IP address in the data distribution output.