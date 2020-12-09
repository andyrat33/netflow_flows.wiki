# NetFlow Flows Visualiser
Welcome to the netflow_flows wiki!
An experiment in visualising NetFlow data to understand duplication of flow data in collection.
Once the visualisation is complete it can be pulled about to adjust how it is displayed in the browser.
See the [example output](https://github.com/andyrat33/netflow_flows/wiki/Example). 

I wondered if I could create a way of visualise the flows from the data to understand duplication and to better plan new collection.

I had previously worked for a global high street bank that had net flow collection going into the SIEM and understanding and removing duplication was a difficult task when your networks span 22 countries with 50,000 endpoints.

I’d used Sankey diagrams before to show flows before so I thought that a Sankey might work. 

Sankey diagrams show a source and endpoint and a tag they go through the width of the flow represents the amount of connections over that flow

As was mentioned we have two different flow types one unidirectional and bidirectional so it’s a little tricky to WRANGLE the data into a consistent format.  So it’s not perfect 

I also summarised all the IP addresses to a subnet so I wasn’t trying to show thousands of endpoints on the diagram, I did the same for Internet Sources and Internet destinations. Otherwise this would be a very very busy graph. 

It’s still pretty busy but the advantage of this graph is that you can move it about to help you understand better what is going on.
